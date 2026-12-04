# DockerToCompose

Convert `docker run` commands into `compose.yaml` in the browser.

Live site: [https://dockertocompose.othrys.be](https://dockertocompose.othrys.be)

## How it works

DockerToCompose runs 100% in the browser. Paste a `docker run` command and the page turns it into Compose YAML on your device: zero uploads, no account required, and zero tracking cookies.

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

To build the static site, run `npm run build` and preview it with `npm run preview`.
