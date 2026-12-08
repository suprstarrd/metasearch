
<p align="center">
  <img src="/public/assets/teto_big.webp" width="100" height="100" alt="Teto">
  <br>

  <p align="center">
    search the web without AI slop. pretty, fast,<br> privacy-friendly metasearch engine.
    <br>
    <strong><a href="#installation">start searching! »</a></strong>
  </p>
</p>

<br>

![demo](./public/assets/demo.png)

<br>

[search.tiago.zip](https://search.tiago.zip) is a lightweight yet powerful metasearch engine focused on user privacy and performance. it sources data from brave search and solves challenges to provide comprehensive answers without tracking or storing user data.

### private by design

no tracking is used by default, and you can search the web with no cookies or accounts. argon2d proof-of-work is used to prevent automation and abuse

we do not log any type of data and your searches are never stored or analyzed.

### bangs, rich answers, snippets

similar to duckduckgo, you can use !bangs to search other sites directly. instant answers for calculations, weather, crypto prices, and more are available right on the results page. we also show previews for lyrics, youtube views, and more.

### fast and better dx

unlike html-only search engines, we start by serving css and html, only sending answers in js later, which results in a much better experience.

most keyboard shortcuts are also supported, and the image tab supports a built-in ai slop remover. on chromium-based browsers, you'll also benefit from view transitions between tabs.

### rich answers

we implement most of brave's rich answer features, including calculator, color picker, timer, weather, cryptocurrency prices, and more.

### json api

once the instance author enables it, you can query the engine over a simple authenticated endpoint and get clean JSON back, no scraping required:

```bash
curl -X POST https://search.tiago.zip/api \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query":"metasearch","type":"web","page":0}'
```

`type` is one of `web`, `images`, or `news` (defaults to `web`), and `page` is a zero-based offset with no cap. keys live in a D1 database (one row per key, so you can label and revoke them individually):

```bash
wrangler d1 create metasearch          # paste the id into wrangler.toml
wrangler d1 migrations apply metasearch --remote

KEY=$(openssl rand -hex 32)
wrangler d1 execute metasearch --remote \
  --command "INSERT INTO api_keys (key, label) VALUES ('$KEY', 'alice')"
```

full docs live at [/api](https://search.tiago.zip/api).

### self-hosting

if you'd like to self-host your own instance, you can either run the js directly with pm2 or use docker.

a prebuilt docker image will be published soon. as for hosting the javascript, cloning the repo, installing modules and running `bun run start` should be enough.

####  serverless

self-hosting does not currently support serverless due to the jwt tokens rotating on restarts, the brave challenge solving system, and the delay in importing bangs

#### proxies

we recommend using proxies to distribute requests when self-hosting. you can set proxies using `CYCLETLS_PROXY`.

#### disabling challenges

if you're self-hosting just for yourself, you might want to disable the PoW by setting `process.env.DISABLE_CHALLENGES` to `true`

### license

all code is licensed under aGPL-v3.0. see [LICENSE](./LICENSE) for more details.
