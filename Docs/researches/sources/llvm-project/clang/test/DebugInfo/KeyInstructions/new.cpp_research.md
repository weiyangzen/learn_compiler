# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/new.cpp

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/new.cpp`
Purpose: tests C++ `new` expressions where allocation, value initialization, and variable assignment should be grouped as one source atom. Checks cover `_Znwm` call, load of `x`, store into allocated memory, store of pointer into `n`, then a later `*n = x` atom. Risk/study: column-sensitive suffix names (`C12`, `C20`, etc.) show this case also cares about same-line multiple operations.
