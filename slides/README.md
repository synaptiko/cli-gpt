# CLI GPT — April 2023

[View the presentation](https://synaptiko.github.io/cli-gpt/)

The talk covers the original design, streamed responses and practical examples.
The code samples describe the project as it was in April 2023.

Edit `slides.md` and keep images in `public/images/`.
Run these commands from this directory with Bun and Node.js 22.12 or newer.

```fish
bun install --frozen-lockfile
bun run dev
```

Run `bun run build` to generate the site in `dist/`.
Publish the contents of that directory at the root of the `gh-pages` branch.
Keep the `.nojekyll` file so GitHub Pages serves all assets.

The layouts and styles are based on Slidev's Apple Basic theme.
See [the theme license](THEME-LICENSE).
