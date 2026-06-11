# Research: sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_analyze.py

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_analyze.py`
Unit coverage for analysis orchestration: report-directory ordering, flag filtering, analyzer invocation/failure forwarding, debug-flag forcing, language/arch continuations, `require` decorator behavior, CTU map merging, and source-to-AST mapping. It treats `libscanbuild.analyze` as `sut` and uses a `Spy` continuation to validate continuation-style data flow. Integration role is safeguarding the most stateful library module. Risk/study note: many tests depend on a real `clang` binary and actual analyzer outputs, so these are closer to narrow integration tests than pure units.
