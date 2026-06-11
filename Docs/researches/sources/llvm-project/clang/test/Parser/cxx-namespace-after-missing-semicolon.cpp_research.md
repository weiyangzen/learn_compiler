# Research: sources/llvm-project/clang/test/Parser/cxx-namespace-after-missing-semicolon.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-namespace-after-missing-semicolon.cpp`
- Purpose: verifies that a missing semicolon after a bad macro-like declaration does not poison later namespace parsing.
- Key items: `UNKNOWN_MACRO_1`, namespace `foo`, `UNKNOWN_MACRO_2`, namespace `baz`.
- Role / risks / notes: recovery/resynchronization test at file scope.
