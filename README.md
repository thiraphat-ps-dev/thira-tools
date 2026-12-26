# Thira Tools

A home page for my small developer tools. Each one is a single HTML file that runs in the browser, and nothing you paste into it is uploaded.

**Live:** https://thiraphat-ps-dev.github.io/thira-tools/

## For everyone

| Tool | What it does |
|---|---|
| [ID Copy Watermark](https://github.com/thiraphat-ps-dev/id-watermark) | Watermark an ID card copy with its purpose and cover private details before sending it (Thai and English) |
| [Photo Under X KB](https://github.com/thiraphat-ps-dev/photo-under-kb) | Shrink photos to fit an upload limit such as 200 KB, at the best quality that fits (Thai and English) |
| [Bill Split + PromptPay QR](https://github.com/thiraphat-ps-dev/bill-split) | Split a bill equally or by item and make a PromptPay QR for each person (Thai and English) |
| [PDF Pages](https://github.com/thiraphat-ps-dev/pdf-pages) | Merge, split, rotate and reorder PDF pages, and turn pictures into a PDF (Thai and English) |

## For developers

| Tool | What it does |
|---|---|
| [GQL Inspector](https://github.com/thiraphat-ps-dev/gql-inspector) | Split a GraphQL cURL into query, variables and headers; view, search and diff JSON responses |
| [HAR Lens](https://github.com/thiraphat-ps-dev/har-lens) | Read a HAR file as a waterfall with findings, and download a redacted copy |
| [CORS Debugger](https://github.com/thiraphat-ps-dev/cors-debugger) | See why the browser blocks a cross-origin request, and the headers that fix it |
| [Type Trace](https://github.com/thiraphat-ps-dev/type-trace) | Read a long TypeScript error as a tree, root cause first |
| [tsconfig Resolver](https://github.com/thiraphat-ps-dev/tsconfig-resolver) | See the options a tsconfig extends chain really applies, with TypeScript 6 defaults and checks |
| [Test Diff Reader](https://github.com/thiraphat-ps-dev/test-diff-reader) | Read Jest and Vitest failures by path, with invisible character differences spelled out |
| [Stack Unminify](https://github.com/thiraphat-ps-dev/stack-unminify) | Map a production stack trace back to original files, lines and function names |
| [Log Lens](https://github.com/thiraphat-ps-dev/log-lens) | Read JSON and text logs as a table, with a level timeline, field filters and one request end to end |
| [EXPLAIN Visualizer](https://github.com/thiraphat-ps-dev/explain-visualizer) | Read a PostgreSQL plan by self time, bad row estimates and disk spills |
| [Git Conflict Reader](https://github.com/thiraphat-ps-dev/git-conflict-reader) | Read and resolve conflict markers, with plain-word sides for merge, rebase and stash |
| [Workflow Graph](https://github.com/thiraphat-ps-dev/workflow-graph) | See a GitHub Actions workflow as a job graph, with expanded matrices and security checks |
| [Layout Shift Inspector](https://github.com/thiraphat-ps-dev/layout-shift-inspector) | Record layout shifts and see the CLS score, what moved and what caused it |
| [Responsive Image Picker](https://github.com/thiraphat-ps-dev/srcset-picker) | See which srcset file the browser picks at each viewport and pixel ratio |
| [Stacking Context Debugger](https://github.com/thiraphat-ps-dev/stacking-context) | See why a z-index is not working: stacking contexts, paint order, who wins |
| [Meta & OG Preview](https://github.com/thiraphat-ps-dev/meta-preview) | See how a link looks on Google, Facebook, X, LINE and others, and the tags to fix |
| [CSP Explainer](https://github.com/thiraphat-ps-dev/csp-explainer) | See what a Content-Security-Policy allows and test whether a resource would load |
| [Cache Explainer](https://github.com/thiraphat-ps-dev/cache-explainer) | See what the browser and a CDN cache from a set of response headers, and for how long |
| [Font Fallback Matcher](https://github.com/thiraphat-ps-dev/font-fallback-matcher) | Get the size-adjust and metric overrides that make a local fallback match a web font |
| [Locale Diff](https://github.com/thiraphat-ps-dev/locale-diff) | Compare translation files: missing keys, placeholder and plural mismatches, untranslated text |
| [A11y Outline](https://github.com/thiraphat-ps-dev/a11y-outline) | See a page's headings, landmarks, accessible names and tab order, with mistakes flagged |
| [Unicode Inspector](https://github.com/thiraphat-ps-dev/unicode-inspector) | See the code points in a string: invisible and look-alike characters, normalization, Thai mark order |
| [Coverage Reader](https://github.com/thiraphat-ps-dev/coverage-reader) | Read an lcov or Istanbul report: what to test next, thresholds, comparison, diff coverage |
| [Semver Range Checker](https://github.com/thiraphat-ps-dev/semver-range-checker) | Explain npm semver ranges and check which versions match |
| [Cookie Inspector](https://github.com/thiraphat-ps-dev/cookie-inspector) | Paste Set-Cookie headers and see whether each cookie is stored and sent with a given request, and why, plus the fixed line |
| [OpenAPI Diff](https://github.com/thiraphat-ps-dev/openapi-diff) | Compare two OpenAPI documents: breaking changes by endpoint, a major-version verdict and a Markdown changelog |
| [.env Diff](https://github.com/thiraphat-ps-dev/env-diff) | Compare .env.example with env files: missing keys, parsing traps per loader (Node, dotenv, Compose, Vite, Next.js) and leaked secrets |
| [Cron Timeline](https://github.com/thiraphat-ps-dev/cron-timeline) | Explain cron expressions and see their next runs in any timezone, with DST, OR-day and step traps (cron, GitHub Actions, Kubernetes, Quartz) |
| [Cascade Court](https://github.com/thiraphat-ps-dev/cascade-court) | See which CSS rule wins each property and why |
| [Compose Graph](https://github.com/thiraphat-ps-dev/compose-graph) | See a docker-compose file as a service graph, with host ports, variables and checks |
| [exports Resolver](https://github.com/thiraphat-ps-dev/exports-resolver) | See which file every import of a package resolves to in Node, bundlers and TypeScript |
| [Changelog Builder](https://github.com/thiraphat-ps-dev/changelog-builder) | Release notes and the next version number from git log output |
| [CODEOWNERS Checker](https://github.com/thiraphat-ps-dev/codeowners-checker) | Who owns each file, which CODEOWNERS line won, and why |
| [Docker Cache Reader](https://github.com/thiraphat-ps-dev/docker-cache-reader) | Which Dockerfile steps run again when a file changes |
| [Gitignore Checker](https://github.com/thiraphat-ps-dev/gitignore-checker) | See which paths a .gitignore ignores, the line that decided it, and why a negation did not work |
| [Scripts Graph](https://github.com/thiraphat-ps-dev/scripts-graph) | See what npm run really runs, in order: hooks, nested scripts, missing scripts and cycles |
| [JWT Inspector](https://github.com/thiraphat-ps-dev/jwt-inspector) | Read a JSON Web Token, its times and risks, and check its signature against a key |
| [Vuln Fix Planner](https://github.com/thiraphat-ps-dev/vuln-fix-planner) | Paste a Trivy, yarn or npm audit result with your lockfile: what brings in each vulnerable package, and the smallest change that fixes it |
| [ERESOLVE Reader](https://github.com/thiraphat-ps-dev/eresolve-reader) | Read an npm peer dependency conflict: who wants which version, and the fixes, safest first |
| [Lockfile Diff](https://github.com/thiraphat-ps-dev/lockfile-diff) | See what changed between two lockfiles |
| [Bundle Receipt](https://github.com/thiraphat-ps-dev/bundle-receipt) | A package.json as a shop receipt, priced by install size |
| [Session Timeline](https://github.com/thiraphat-ps-dev/session-timeline) | See where a Claude Code session spent its time |
| [Flow Board](https://github.com/thiraphat-ps-dev/flow-board) | A keyboard-first kanban board with WIP limits, cycle time and cards that block cards |
| [Pixel Portrait](https://github.com/thiraphat-ps-dev/pixel-portrait) | Turn a photo into a pixel-art avatar |
| [Commit City](https://github.com/thiraphat-ps-dev/commit-city) | Your GitHub contributions as a pixel city at night |

Each tool lives in its own repository. This repository only holds the index page (`index.html`, no build step).

## Adding a tool

Copy one `<article class="tool">` block in `index.html`, change the links, text and preview SVG, and set `data-tags` to one of the filter keys (`api`, `ts`, `test`, `debug`, `db`, `ci` for Git, CI and Docker, `perf`, `sec`, `i18n`, `a11y`, `seo`, `css`, `deps`, `ai`). Tools for non-developers go in the `#everyone` section with `data-tags="everyone"`.

## License

MIT
