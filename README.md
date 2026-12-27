# Zero-Myth Live Browser Entropy & Fingerprint Auditor

Open `index.html` from disk or publish the same file on GitHub Pages. The tool is free, requires no login and runs with Wi-Fi turned off.

### Verify live

1. Open the same page at the same zoom on the same display in a regular Chrome window and a fresh Incognito window. Check **Browser storage**, **Measured scan time** and both full SHA-256 IDs. Use **Copy Hash** in one window and paste into the other. **MATCH** means the two scans returned the same composite. Browser settings, API availability and anti-fingerprinting protections can change individual results.
2. Open DevTools → Network, reload the page, then re-run the scan and export an audit. Check for zero outgoing probe requests. When hosted, the page itself is one initial document request. The monitor counts page resource timings where available and reports intercepted fetch, XHR and beacon attempts separately. The browser’s CSP enforces `connect-src 'none'`.
3. Move the log-scale crowd slider and try each defense mode. The five entropy totals come from the episode data. The defense bars allocate those totals for illustration, and Brave’s two example site IDs demonstrate session-scoped variation. The live probe results and composite remain visible for comparison. Expected matches are `N / 2^H`. The odds of at least one match use `1 − (1 − 2^−H)^N` under a uniform, independent visitor model.

### Local processing

- The seven probes run in memory. The page reads visible cookie and localStorage counts, writes no browser storage and uses no analytics or third-party assets. A blocked storage API is shown as unavailable.
- The fingerprint uses the same pure-JS SHA-256 on disk and on a website. It includes the seven live signals in a fixed order, excluding timing, storage, origin and secure-context navigator fields (Client Hints and device memory). It uses the primary language because private windows can replace secondary language preferences. The full language list is visible and included in the export. A match identifies equal inputs to this scan.
- **Export Local Audit JSON** downloads the live readouts and selected model to your device. The file contains your fingerprint and browser details. Share it only with people you intend to receive that data.

### Automated check

From the episode directory, run `node tools_src/test_tool.mjs`. It checks the page policy and assets, runs the inline script in a simulated browser, compares SHA-256 outputs with Node’s implementation, and exercises scan, comparison, crowd and mode controls, network interception and JSON export.

Made by Zero Myth Lab.
