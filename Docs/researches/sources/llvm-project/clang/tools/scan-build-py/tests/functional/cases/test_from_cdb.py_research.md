# Research: sources/llvm-project/clang/tools/scan-build-py/tests/functional/cases/test_from_cdb.py

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/cases/test_from_cdb.py`
Exercises `analyze-build` from prepared compilation databases. It checks output-directory retention, exit-code semantics, HTML/plist/SARIF output counts, failure-report generation, and report title behavior. Dependencies are the templated JSON fixture files and filesystem globbing of output artifacts. Risks: file-count assertions couple tests to analyzer output granularity and current report naming conventions.
