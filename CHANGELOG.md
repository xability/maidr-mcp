# CHANGELOG

<!-- version list -->

## v0.2.2 (2026-12-21)

### Bug Fixes

- **deps**: Load maidr.js 5.2.0
  ([`a21b102`](https://github.com/xability/maidr-mcp/commit/a21b102215b875ef9dbebbca7cdf7aba57c175e8))


## v0.2.1 (2026-12-14)

### Bug Fixes

- **deps**: Load maidr.js 5.1.0
  ([`d5a767c`](https://github.com/xability/maidr-mcp/commit/d5a767cb2f4f1c233587765c73984847b55a5bd3))


## v0.2.0 (2026-12-07)

### Bug Fixes

- **deps**: Load maidr.js 5.0.0
  ([`304c18f`](https://github.com/xability/maidr-mcp/commit/304c18fdac1d7710badbdbc6817b0d3f3656d7c2))

### Chores

- Relicense under MIT ([#20](https://github.com/xability/maidr-mcp/pull/20),
  [`266498e`](https://github.com/xability/maidr-mcp/commit/266498eb62aa32f898f8e9bd723e24e2f2fe86cf))

### Breaking Changes

- Maidr-mcp is now licensed under the MIT License instead of GPL-3.0-or-later.


## v0.1.5 (2026-11-23)

### Bug Fixes

- **deps**: Load maidr.js 4.18.0
  ([`a9dd817`](https://github.com/xability/maidr-mcp/commit/a9dd81797b343f9888f4a65167d93d100c75f0d6))

- **deps**: Load maidr.js 4.18.1
  ([`99081f9`](https://github.com/xability/maidr-mcp/commit/99081f9b3b42aba3943723e78ba8ef74880339bd))

### Continuous Integration

- Raise playwright-core to 1.65.1, which installs chromium on ubuntu 26.04
  ([#25](https://github.com/xability/maidr-mcp/pull/25),
  [`7b65926`](https://github.com/xability/maidr-mcp/commit/7b659264fe7bc24b004ba9165402068ec4e971ed))


## v0.1.4 (2026-11-09)

### Bug Fixes

- **deps**: Declare six runtime dependency and cancel obsolete PR checks
  ([#22](https://github.com/xability/maidr-mcp/pull/22),
  [`595a15a`](https://github.com/xability/maidr-mcp/commit/595a15acd84b8aaca6ba5cad97556d3450ebbd19))

- **deps**: Load maidr.js 4.17.0
  ([`c7c4732`](https://github.com/xability/maidr-mcp/commit/c7c47329ef8f7e26902b6d47186b4f8049954670))


## v0.1.3 (2026-10-19)

### Bug Fixes

- **deps**: Load maidr.js 4.16.0
  ([`d79fc65`](https://github.com/xability/maidr-mcp/commit/d79fc655988ccb3225f4d38a4f81bc9135346314))


## v0.1.2 (2026-10-12)

### Bug Fixes

- Keep show_chart to charts shown in the conversation
  ([#18](https://github.com/xability/maidr-mcp/pull/18),
  [`0a1c7c8`](https://github.com/xability/maidr-mcp/commit/0a1c7c8cb28dc66a1b90da46b33939d28f60695d))

- **deps**: Load maidr.js 4.15.0
  ([`fc97dff`](https://github.com/xability/maidr-mcp/commit/fc97dff771dc9f6bf6672d5a2de28e677dfc2b46))

### Documentation

- Add example prompts by scenario and chart type
  ([#17](https://github.com/xability/maidr-mcp/pull/17),
  [`0b485a8`](https://github.com/xability/maidr-mcp/commit/0b485a8725fe975db914510caa7038c9c124e66d))


## v0.1.1 (2026-10-05)

### Bug Fixes

- **deps**: Load maidr.js 4.14.0
  ([`9e50d9c`](https://github.com/xability/maidr-mcp/commit/9e50d9c694672aedc6f05fd4821c64ebea9b22a1))

### Documentation

- Remove pre-release distribution note ([#16](https://github.com/xability/maidr-mcp/pull/16),
  [`3085f1a`](https://github.com/xability/maidr-mcp/commit/3085f1a0ef5f83c4d171d609e65a038de8b22342))


## v0.1.0 (2026-10-02)

### Continuous Integration

- Move the release's state check into a tested script
  ([#14](https://github.com/xability/maidr-mcp/pull/14),
  [`1f950bf`](https://github.com/xability/maidr-mcp/commit/1f950bf7d656cc16a270829c4559ceef26321486))

- Raise the maidr.js pin and py-maidr lock automatically
  ([#11](https://github.com/xability/maidr-mcp/pull/11),
  [`4d0df9b`](https://github.com/xability/maidr-mcp/commit/4d0df9b9c7df373544e0fcbc36a58700aaf31ec8))

- Release to PyPI, GHCR and the MCP Registry with semantic-release
  ([#12](https://github.com/xability/maidr-mcp/pull/12),
  [`bea9764`](https://github.com/xability/maidr-mcp/commit/bea976462ebdb2d63828e45ebd0242af6c50d354))

- Review pull requests with Claude ([#3](https://github.com/xability/maidr-mcp/pull/3),
  [`ed71e7a`](https://github.com/xability/maidr-mcp/commit/ed71e7a82354dec75dcbad42f2b0870f680c0b9a))

- Run the maidr update's write jobs only from main
  ([#15](https://github.com/xability/maidr-mcp/pull/15),
  [`eaee9ff`](https://github.com/xability/maidr-mcp/commit/eaee9ffba353909487743b0c1298119ae03d3091))

### Documentation

- Describe connecting ChatGPT without a public address
  ([#2](https://github.com/xability/maidr-mcp/pull/2),
  [`3215fb0`](https://github.com/xability/maidr-mcp/commit/3215fb08e97b59933b0f8bd74f9a2cce5feb96ef))

### Features

- Add an optional access token for the http transport
  ([#7](https://github.com/xability/maidr-mcp/pull/7),
  [`bd05c57`](https://github.com/xability/maidr-mcp/commit/bd05c57b6304670b264a3e45f2ad778676b80a5d))

- Change a shown chart in place with update_chart
  ([#5](https://github.com/xability/maidr-mcp/pull/5),
  [`ddb57a6`](https://github.com/xability/maidr-mcp/commit/ddb57a618540a6414aeea93ee1a7120bef265751))

- Draw step, violin, pie and candlestick charts and scatter trend lines
  ([#8](https://github.com/xability/maidr-mcp/pull/8),
  [`cdf4d27`](https://github.com/xability/maidr-mcp/commit/cdf4d270805eacb3a8102522b1513bd0f4383380))

- Fall back to short polls when a host cuts the view's long poll
  ([#6](https://github.com/xability/maidr-mcp/pull/6),
  [`9af60d0`](https://github.com/xability/maidr-mcp/commit/9af60d01df3d657032dbedb70da2760622ef06ad))

- Let the model take the reader into the chart when they ask
  ([#10](https://github.com/xability/maidr-mcp/pull/10),
  [`1d76516`](https://github.com/xability/maidr-mcp/commit/1d76516a6f2f235db67579bf57ad029b4a6c53cc))

- Relay maidr's command tools and tell the reader what waits for them
  ([#9](https://github.com/xability/maidr-mcp/pull/9),
  [`7b902d5`](https://github.com/xability/maidr-mcp/commit/7b902d5e77e321ca817846ad0305105372acf9d4))

- Show accessible maidr charts in ChatGPT and Claude, and let the model move the reader
  ([#1](https://github.com/xability/maidr-mcp/pull/1),
  [`7ed7dbe`](https://github.com/xability/maidr-mcp/commit/7ed7dbece7d75eb7eab9bc00712724d3c18a44be))
