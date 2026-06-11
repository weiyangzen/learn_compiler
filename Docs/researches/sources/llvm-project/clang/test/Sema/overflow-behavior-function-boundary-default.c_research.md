# Research: sources/llvm-project/clang/test/Sema/overflow-behavior-function-boundary-default.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/overflow-behavior-function-boundary-default.c`
- Purpose: confirms no diagnostics are emitted by default when overflow-behavior-qualified integers cross ordinary function boundaries.
- Key symbols: `func_no_obt*`, locals `w` and `uw`.
- Integration/risk/study: complements the experimental feature by asserting warnings are opt-in.
