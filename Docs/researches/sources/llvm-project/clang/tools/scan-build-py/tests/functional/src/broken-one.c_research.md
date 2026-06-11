# Research: sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/broken-one.c

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/broken-one.c`
Negative analyzer fixture: includes a nonexistent header to force a compiler/analyzer failure path. Integration role is validating failure-report generation and non-clean report directories. Risk/study note: this is a pure compile-break test, not a semantic analyzer bug.
