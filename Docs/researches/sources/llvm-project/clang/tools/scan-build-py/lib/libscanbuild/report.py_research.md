# Research: sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/report.py

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/report.py`
Consumes analyzer outputs and assembles cover reports, crash listings, and merged SARIF. Key symbols are `document`, `assemble_cover`, `read_bugs`, `read_crashes`, `merge_sarif_files`, parsers (`parse_bug_html`, `parse_bug_plist`, `parse_crash`), and formatting helpers like `commonprefix`, `escape`, and `comment`. It depends on plist/json parsing, clang version lookup, static resource copying, and duplicate filtering. Integration role: this is the terminal reporting stage called by both main entry points after analysis completes. Risks: HTML parsing is based on comment markers embedded in analyzer reports, so format drift in clang HTML output would break extraction; SARIF merge mutates nested `message` objects recursively and assumes embedded links only need run-index rewrites. Study notes: HTML report generation is skipped when no bugs/crashes are found, while SARIF merge still produces `results-merged.sarif` if SARIF per-run files exist.
