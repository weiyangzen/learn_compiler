# Research: sources/llvm-project/clang/test/DebugInfo/CXX/globalinit-loc.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/globalinit-loc.cpp`
Purpose: verifies `_GLOBAL__sub_I_*` helper subprograms are artificial and not associated with a source line, even when surrounding code comes from line-directive-altered headers. Key symbols are class `A`, global `a`, and `f()`. Study note: line `0` scope is intentional.
