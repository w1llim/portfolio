# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with
code in this repository.

## What this is

William Lam's personal portfolio site — a hand-written static site hosted on
**Vercel**, live at **`https://portfolio.willim.tech/`** (custom subdomain,
configured in the Vercel project's domain settings — there is no `CNAME`
file; that was a GitHub Pages mechanism this repo no longer uses). GitHub
Pages is switched off, so `https://w1llim.github.io/portfolio/` no longer
serves the site. It is a Year 12 /
HSC 2026 portfolio: cadets, white crane kung fu, projects, and a
cybersecurity-themed interactive "Ops Lab".

There is **no build step, no bundler, no package manager, and no dependencies.**
Every page is a single self-contained `.html` file with its CSS in a `<style>`
block and its JS in a `<script>` block at the bottom. Do not introduce a build
pipeline, a framework, or an `npm` install unless explicitly asked.

The one third-party library in the site is a minified copy of **jsQR**, pasted
inline in `ops/index.html` for the QR decoder. Vendoring like that — a single
self-contained blob, no package manager — is the only accepted shape for a
dependency here.

## Layout

| URL       | File               | Contents                                       |
| --------- | ------------------ | ---------------------------------------------- |
| `/`       | `index.html`       | hero, mission, command, kung fu, major works, projects, timeline, toolkit, resume (on-page record + assets/william-qian-lam-resume.pdf, kept in sync; no phone, email, address or availability), contact + docked terminal |
| `/ops/`   | `ops/index.html`   | Ops Lab — 5 stages of interactive security tools |
| `/blog/`  | `blog/index.html`  | field notes (currently placeholder post cards)  |
| —         | `404.html`         | 404 handler (served by Vercel's static routing), standalone styles |

Supporting files: `robots.txt`, `sitemap.xml`, `assets/og-image.png`,
`projects/` (coursework artifacts — PDFs, `.pkt`, `.accdb`, `.xlsx`, plus
per-task `README.md` files), `.claude/` (skills + `launch.json`).

`projects/` is a document archive, not site code — the binaries there are
submitted schoolwork. Leave them alone unless the task is about them.

## Conventions that matter

**Clean URLs.** Extensionless paths come from directory `index.html` files.
Internal links — page to page, and into `projects/` — are always relative
(`ops/`, `../`, `../blog/`, `projects/…`), which keeps the files host-agnostic and
lets them serve from any root or subpath, including Vercel preview URLs. An absolute `https://portfolio.willim.tech/` URL appears **only** in
canonical/OG/JSON-LD/sitemap/robots tags and in `404.html`'s uplink (that one
has to be absolute — a 404 can be served at an unknown depth). Never hard-code a host, or the `/portfolio/` prefix, in a
link between pages. Adding a page means adding a directory with an
`index.html`, plus a `sitemap.xml` entry.

**Theme.** Dark and light. Colours come from CSS custom properties on `:root`
(`--bark`, `--kraft`, `--phos`, `--threat`, `--moss`, `--olive`, …), overridden
under `html[data-theme="light"]` with the mission section's palette (kraft
paper, ink `#241C12`, moss `#33512F` as the accent, stamp red `#8A2F1F`).
Several are also exposed as raw RGB channels (`--kraft-rgb`, `--phos-rgb`,
`--shadow-rgb`, …) so translucent layers can set their own alpha in both
themes. **Never hard-code a hex colour in new markup** — use a variable, and
check it in light mode. The mission band keeps its own fixed inks (`--paper`,
`--ink`, `--ink-2`, `--field`, `--stamp`); canvases read theme colours from
variables (`--slip-*`, `--rain*`) on the `themechange` event; ops status inks
are `--flag`, `--amber`, `--gold`, `--lime`, `--orange`; `#netCanvas` stays dark.

An inline `<head>` script on every page (404 included) sets `data-theme`
before first paint: saved `localStorage.theme` wins, then
`prefers-color-scheme`, then dark. The `Theme` module (`Theme.get()` /
`Theme.set()`) right after `reduceMotion` keeps `#themeToggle`'s label,
`<meta name="theme-color">` (`#211A10` / `#E5DCC7`) and storage in step,
follows OS changes until the visitor picks, and syncs tabs. Every terminal has
`theme <light|dark|toggle>`.

**Terminal.** Both `index.html` and `ops/index.html` carry the same docked
terminal (`#termShell` / `#terminal`), with command tables defined near the
bottom of each file: `SHELL` (command → output lines), `SECTIONS` (`cd <name>`
→ element id), `STAGES` (`cd ops-lab/<stage>` → ops stage id), `FASTFETCH`,
`PROJECTS`, `MAJORWORKS`. Supports minimise, fullscreen (`⛶` / `fullscreen` /
`esc`), and cross-page `cd`. **The two copies must stay in sync** — a command
added to one page should be added to the other, and `help` / `ls` output kept
consistent.

**Hero blueprint.** The index hero is drawn as a plotting sheet: `.bp` (map
grid, CSS-counter easting/northing labels, moss glow) fills the full-bleed
`.hero` section, whose content sits in `.hero-in`; the bearing ring
(`svg.bp-ring`) and the console's detail tag hang off `#termSlot`, and
`.bp-dim` dimension lines show live px sizes (`[data-dim]`, filled by a
`ResizeObserver`). All of it is `aria-hidden` and `bp-` prefixed — bare names
like `.dim` are already used by terminal output lines.

**Reveal animations.** Most content uses `.reveal` (plus `.d1`/`.d2`/`.d3`
stagger classes) faded in by an IntersectionObserver. Headings use
`data-scramble-scroll` for the text-scramble effect. Both honour
`prefers-reduced-motion`.

**Ops Lab stages.** `ops/index.html` is organised into five anchored stages —
`#stage-observe`, `#stage-extract`, `#stage-decode`, `#stage-crypto`,
`#stage-synthesize` — each holding `.panel` cards titled in their `.term-bar`
(`xxd + strings`, `exiftool --scan`, `stego --lsb`, `qr --decode`,
`xor --brute`, `caesar`, `subst --keyed`, `vigenere --crack`, `sha256 --avalanche`,
`hashid`, `passwd --audit`, `rsa --toy`, `jwt --decode`, `date --epoch`,
`uuid --inspect`, `diff --compare`, the Magic Decoder, grep, and more).
Everything runs **client-side only** — no network calls, no uploads; dropped
files never leave the browser. Keep it that way.

**Pipe bus.** Tool stdout moves between panels through `Pipe.publish(id, text)`
/ `Pipe.get(id)` / `Pipe.onUpdate(fn)`, with
`Pipe.bindSelect({select, corpus, render, titleEl, titles, labelEl, labels})`
doing the standard stdin wiring: `paste` is an editable buffer, any other
stream is a read-only mirror that re-renders whenever its producer republishes.
Adding a stream id means adding an `<option>` to **every** consumer — freq,
flaghunter, grep, diff A *and* B, entropy — plus an entry in each of their
`TITLES` and `LABELS` maps. A module that publishes during init must be defined
*after* the `Pipe` IIFE in the script block, or it throws on load.
`.pipe-btn[data-pipe="x"]` means specifically "point grep's stdin at stream x";
a bare `.pipe-btn` is only the shared button style (`xor ▸ magic`), and
`[data-copy-target]` buttons are wired generically near the bottom of the file.

**Adding a panel.** Wrap it in `.ops-solo` (full width) or one of the grids —
`.ops-grid2` is *three* columns and `.ops-grid3` is *two*, so the names don't
track the counts. Then bump `<span class="count">N live modules</span>` and the
three `<head>` descriptions (`description`, `og:description`,
`twitter:description`) that enumerate the tools. Panel form controls are styled
only for `textarea`, `input[type=text]`, `input[type=datetime-local]`,
`input[type=range]` (inside `.shift-row`) and `select.grep-src` — anything
else, `input[type=number]` especially, renders as a raw browser default. Rows
that show and hide do it with an inline `style="display:none"` toggled in JS,
not `[hidden]`.

The `freq --analyze` panel's auto-solver carries a compiled English model: the
676-character `BIGRAM` table (26×26 letter-pair scores, `charCode − 33`, built
offline from word-frequency data) and the `COMMON` word list. Both are
generated constants — retune the solver, not the numbers, and keep the table
free of `'` and `\` so it stays a plain single-quoted literal.

**Style.** Compact hand-written HTML/CSS/JS: 2-space indent, single quotes in
JS, `const`/`let`, IIFE modules (`const Pipe = (function(){…})()`) for anything
with private state, lowercase-terminal voice in UI copy, and short `/* … */`
comments explaining *why*. Match the surrounding code rather than reformatting
it. Accessibility is maintained deliberately — keep `aria-label`,
`aria-pressed`, `role`, and `aria-live` attributes intact on interactive
elements.

## Running and verifying

No build. Serve the repo root over HTTP (relative links and `fetch` need a real
origin — don't open files with `file://`):

```bash
python3 -m http.server 8901
```

`.claude/launch.json` defines the same thing on port 8137.

For browser-driven verification, see the **`verify` skill**
(`.claude/skills/verify/SKILL.md`). Playwright itself is not vendored, so
`npm install playwright` into a scratch directory first — the browser binary is
already on the machine at `/opt/pw-browsers/chromium`. The skill documents the
Playwright recipe and the
gotchas (the floating hero terminal needs `{ force: true }` clicks, wait for
`.reveal` elements before screenshotting, disable smooth scrolling before
programmatic scrolls, and Google Fonts failing behind the sandbox proxy is
environmental, not a regression).

After changing shared UI (nav, terminal, theme), check **every** page — index,
ops, blog (and its posts), 404 — in both themes, since the code is duplicated
per page.

## Git

Default branch is `main`. Commit messages are short, imperative, sentence-case
descriptions of the change ("Add light mode with header toggle and terminal
commands", "Drop .html from the site's URLs"). No prefixes or issue tags.
