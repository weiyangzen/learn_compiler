# Research: sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_report.py

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_report.py`
Extensive unit coverage for report parsing/formatting and SARIF merging. It tests HTML/plist crash parsing, path chopping/common-prefix logic, and complex SARIF run-index rewriting including double-digit overflow cases. Integration role is important because report correctness is largely parser/string-processing driven. Risk/study note: these tests imply SARIF merge semantics are append-only across runs, not structural deduplication.
