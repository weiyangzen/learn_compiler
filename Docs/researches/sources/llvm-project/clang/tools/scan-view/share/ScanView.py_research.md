# Research: sources/llvm-project/clang/tools/scan-view/share/ScanView.py

Source group: `group-006104-c764104b4416`
Grouped report: `Docs/researches/groups/group-006104-c764104b4416_research.md`

## `sources/llvm-project/clang/tools/scan-view/share/ScanView.py`
- Purpose: lightweight HTTP server for browsing scan-view results, patching report HTML on the fly, and driving bug submission/open-file actions.
- Important symbols/config: regex tables `kReportFileRE`, `kBugKeyValueRE`, `kReportCrashEntryRE`, and `kReportReplacements` implement HTML annotation/rewrite behavior; `kShare` locates static assets; `kConfigPath` is `~/.scanview.cfg`.
- Core types: `ReporterThread` runs reporter submission off the request path but is then synchronously waited on; `ScanViewServer` owns `root`, `reporters`, `options`, and persistent `config`; `ScanViewRequestHandler` handles `/report/<id>`, `/report_submit`, `/report_crashes`, `/open/<id>`, `/quit`, and static file serving.
- Dependencies: `http.server`, `configparser`, filesystem access, `Reporter`, and `startfile`; integrates directly with scan-build output files like `report-*.html` and crash metadata embedded in `index.html`.
- Integration role: this is the glue between generated analyzer reports and reporting backends. It enriches report pages with “Report Bug” and “Open File” links and constructs bug descriptions/attachments from analyzer artifacts.
- Risks: the file is partly Python-2-shaped despite Python-3 imports (`headers.getheader`, `Thread.isAlive()`, `reload(...)` without visible import, `e.message`), so runtime compatibility is suspect; POST body handling passes raw bytes into `parse_query()`, which expects string operations; many paths use direct string interpolation into HTML; `send_path()` only checks `startswith(root)` and assumes patched text files decode as UTF-8.
- Study notes: `get_report_context()` is the main place where analyzer outputs are translated into user-facing bug text and attachment sets. `send_patched_file()` is where report HTML is rewritten before being served.
