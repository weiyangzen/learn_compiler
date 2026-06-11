# Research: sources/llvm-project/clang/utils/analyzer/CmpRuns.py

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/analyzer/CmpRuns.py`
Purpose: compares two static analyzer result sets, primarily plist diagnostics, and optionally their embedded statistics.

Important symbols/configuration:
- `ResultsDirectory`, `SingleRunInfo`, `AnalysisRun`, `AnalysisReport`, `AnalysisDiagnostic` model runs and diagnostics.
- `AnalysisDiagnostic.get_issue_identifier()` hashes a diagnostic by file/context/content hash, which is the strict identity key.
- `compare_results()` groups diagnostics by location, matches exact identifiers first, then “similar” diagnostics by shared key fields, and classifies added/removed/modified reports.
- `derive_stats()` and `compare_stats()` aggregate plist statistics plus diagnostic path lengths.
- `dump_scan_build_results_diff()` is the main reporting entrypoint used by SATest.

Dependencies/integration:
- Consumes scan-build plist output, optionally HTML report filenames and embedded JSON statistics.
- Imported by `SATest.py` and `SATestBuild.py`.

Risks:
- Similarity matching is location-local and quadratic within each location bucket; usually acceptable because buckets are small.
- `__eq__`/`__hash__` are based solely on issue identifier, so different diagnostics that collide on that identifier compare equal.
- Data format assumptions are explicit; plist schema drift can break parsing.

Study notes:
- The distinction between exact match, modified, and location-only presence is core to the SATest regression model.
- Histogram support is optional and requires `matplotlib`.
