# Research: sources/llvm-project/clang/utils/analyzer/SATestBuild.py

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/analyzer/SATestBuild.py`
Purpose: main implementation of static analyzer regression testing: acquire project sources, patch them, run scan-build or direct analysis, normalize outputs, and compare against references.

Important symbols/configuration:
- Global config defines script names (`download_project.sh`, `cleanup_run_static_analyzer.sh`, `run_static_analyzer.cmd`), directory names (`CachedSource`, `PatchedSource`, `ScanBuildResults`, `RefScanBuildResults`), default checker set, and job parallelism (`MAX_JOBS`).
- `TestInfo` packages per-project execution settings.
- `RegressionTester` runs projects serially or via worker threads.
- `ProjectTester` owns the project lifecycle: `test()`, `build()`, `scan_build()`, `analyze_preprocessed()`, source download/patching, and config generation.
- Utility functions handle result validation, reference normalization, diffing, log cleanup, and empty plist/folder removal.

Dependencies/integration:
- Core dependencies: `CmpRuns`, `SATestUtils`, `ProjectMap`, `plistlib`, `patch`, `git`, `scan-build`, `clang`, project-local scripts.
- `SATest.py` uses this as its main engine; `SATestAdd.py`, `SATestBenchmark.py`, and `SATestUpdateDiffs.py` reuse pieces.

Risks:
- Extensive `shell=True` subprocess usage with formatted strings; practical here but shell-sensitive.
- Many failure paths call `sys.exit`, making library-style reuse harder.
- `check_build()` treats analyzer failures as fatal and dumps only the first few logs.
- `normalize_reference_results()` strips `clang_version` and HTML paths from references, which is necessary for stable diffs but can hide environment drift.
- Threaded execution depends on thread-local loggers; exceptions inside worker threads set a failure flag and re-raise.

Study notes:
- The two project modes matter: mode `1` uses scan-build command files, other modes analyze preprocessed files directly.
- The reference-vs-new comparison contract is largely encoded through `CmpRuns` plus path normalization here.
