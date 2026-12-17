# vintage-proxies

[![Build cryanc](https://github.com/tommiec/vintage-proxies/actions/workflows/build-cryanc.yml/badge.svg)](https://github.com/tommiec/vintage-proxies/actions/workflows/build-cryanc.yml)

Three web proxies in one Docker Compose stack, so a vintage Mac can still browse
the modern web. Built for an iMac G3 running Mac OS X Tiger.

![Aquafox on the iMac G3 loading Wikipedia via Macproxy](assets/screenshot.jpg)

> [!WARNING]
> **Isolate both the proxies and the vintage machine with your firewall.** The
> proxies have no authentication, and the vintage machine runs an operating
> system without security updates.
>
> - **Only the vintage machine may use the proxies.** Block the proxy ports from
>   every other network, VPN included. Whoever can use a proxy reaches, through
>   it, everything the Docker host can reach: its admin pages, your router.
> - **Never expose the proxies to the internet.** No port forwards.
> - **Put the vintage machine in its own network,** such as an IoT VLAN, with no
>   access to your other networks and preferably no direct internet access, so
>   all its web traffic goes through the proxies.
> - **A router cannot filter traffic within one subnet:** other devices in the
>   Docker host's own network can always reach the proxies.
> - **No banking or other sensitive logins.** Macproxy sends the first request
>   to a site unencrypted, and WebOne sees all HTTPS in plain text.

## The three proxies

### [Macproxy Classic](https://github.com/rdmark/macproxy_classic), port `5003`: simplifies

Fetches the page and rewrites it into plain HTML: removes scripts and
stylesheets, shrinks images to JPEGs of at most 512x342, and turns every
`https://` link into `http://`. Built-in extensions give simple versions of
Wikipedia, Reddit, the Wayback Machine and a few other sites. The vintage
browser only ever speaks plain HTTP.

- **Setup:** only the proxy setting.
- **Watch out:** Macproxy does not accept HTTPS from the browser, so an
  `https://` address you type yourself fails. Towards the website it requests
  the `http://` page first and follows the site's redirect to HTTPS: that first
  request, form data included, travels unencrypted.

### [WebOne](https://github.com/atauenis/webone), port `8091`: translates

Keeps the page largely intact and converts only what the old browser cannot
handle, such as modern image formats and character sets. For HTTPS it sits in
the middle: the browser's encrypted connection ends at WebOne, which opens its
own modern TLS connection to the website.

- **Setup:** import WebOne's certificate authority once in every browser:
  `http://<host-IP>:8091/WebOneCA.crt`. Aquafox has its own certificate
  manager; Safari uses the system keychain.
- **Watch out:** this is a deliberate man-in-the-middle. WebOne sees all HTTPS
  traffic in plain text, and whoever obtains its CA key can impersonate any
  website to your vintage machine. Pages are heavier and slower than through
  Macproxy.
- **Keep the CA:** WebOne generates its CA in `/etc/webone` inside the
  container. Without persistence, every recreation of the container (each
  image update) creates a new CA that every browser must import again. Persist
  it on the host in one of two ways:

  - **Recommended: mount only the CA files.** The rest of `/etc/webone` stays
    from the image, so configuration updates still arrive. Copy the CA out of
    the running container once, then mount both files back read-only:

    ```sh
    mkdir webone
    docker cp webone:/etc/webone/ssl.crt webone/ssl.crt
    docker cp webone:/etc/webone/ssl.key webone/ssl.key
    sudo chown "$(docker exec webone id -u)" webone/ssl.key
    sudo chmod 600 webone/ssl.key
    ```

    ```yaml
        volumes:
          - ./webone/ssl.crt:/etc/webone/ssl.crt:ro
          - ./webone/ssl.key:/etc/webone/ssl.key:ro
    ```

    If a file is missing at startup, Docker creates a directory in its place
    and WebOne fails to start.

  - **Simplest: a named volume for the whole folder,** `webone:/etc/webone`
    plus a top-level `volumes: {webone: {}}`. Docker fills it from the image on
    the first start and the CA stays in it, with no copy step. The drawback:
    the configuration stays at the version of that first start, and later
    image updates to it only arrive after you remove the volume, which also
    discards the CA.

  Keep a private backup of the key and never commit it (`webone/` is in
  `.gitignore`): whoever has it can issue certificates your vintage browsers
  trust.

### [Crypto Ancienne (`carl`)](https://github.com/classilla/cryanc), port `8767`: TLS for Mac OS 9

Handles the TLS to the website for browsers that cannot, such as Classilla on
Mac OS 9. It expects a plain proxy request with a full URL and does not support
`CONNECT`, so modern browsers cannot use it.

- **Setup:** HTTP proxy in Classilla.
- **Watch out:** no certificate validation at all, so carl cannot tell a real
  website from a fake one.

## Why HTTP via Macproxy and HTTPS via WebOne

Each proxy covers the other's gap. Macproxy is fast and needs no certificate,
but cannot take HTTPS; WebOne can, but is slower and needs its CA installed.

Macproxy rewrites links to `http://` and follows redirects itself, so most
browsing stays on Macproxy. WebOne gets the HTTPS requests the browser makes on
its own: typed or bookmarked `https://` addresses and, in browsers with HSTS
such as Aquafox, sites the browser upgrades to HTTPS by itself. Safari on Tiger
predates HSTS.

## Run

Needs Docker with Compose v2 on a Linux host. Tested on a Synology DS920+ (x86_64).

```sh
cp .env.example .env   # set PROXY_HOSTNAME to this host's LAN IP
docker compose up -d
```

To change a host port, edit the left side of its mapping in `compose.yaml`.

## Configure the browser

| Browser setting | Value |
| --- | --- |
| HTTP proxy | `<host-IP>:5003` (Macproxy) |
| HTTPS / SSL proxy | `<host-IP>:8091` (WebOne) |
| No proxy for | `<host-IP>` |

- **Safari (Tiger):** System Preferences > Network > Ethernet > Proxies:
  Web Proxy (HTTP) and Secure Web Proxy (HTTPS).
- **Aquafox (Tiger):** Preferences > Advanced > Network > Settings > Manual
  proxy configuration: HTTP Proxy and SSL Proxy.
- **Classilla (OS 9):** HTTP proxy `<host-IP>:8767` (carl) instead.

Then import the WebOne certificate (see above) and browse normally; do not open
the proxy address itself. Test with `http://frogfind.com/` and a typed
`https://example.com/`. If a page looks broken through Macproxy, temporarily
set the HTTP proxy to `8091` as well.

## Updating

All images use `:latest` and carry a Watchtower label. Without Watchtower:

```sh
docker compose pull && docker compose up -d
```

Check a few pages on the vintage machine afterwards; a running container is
not proof that browsing works.

carl has no upstream image. GitHub Actions builds `cryanc/Dockerfile` and
publishes `ghcr.io/tommiec/cryanc-carl:latest` whenever `cryanc/` changes. To
build it yourself, run `docker build -t ghcr.io/tommiec/cryanc-carl:latest cryanc`.
In a fork, the workflow publishes under your own account: make the GHCR package
public and change the image name in `compose.yaml`.

## Credits

This repository only wraps upstream projects; thanks to their authors.

| Project | Author | Source | License |
| --- | --- | --- | --- |
| Macproxy Classic | rdmark | <https://github.com/rdmark/macproxy_classic> | BSD-3-Clause |
| WebOne | WebOne Development Team | <https://github.com/atauenis/webone> | WebOne permissive license |
| WebOne Docker image | u306060 / way5 | <https://github.com/way5/docker-webone> | Image packaging |
| Crypto Ancienne | Cameron Kaiser | <https://github.com/classilla/cryanc> | No standard license metadata; check upstream before redistributing modified builds |

The MIT license covers this repository's compose file, Dockerfile, and
documentation, not the upstream software or images.

## AI usage

AI was used as a sounding board for Docker, Compose and troubleshooting decisions. The architecture, implementation, validation and maintenance are mine.
