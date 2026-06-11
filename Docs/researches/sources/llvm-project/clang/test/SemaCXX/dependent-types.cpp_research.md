# Research: sources/llvm-project/clang/test/SemaCXX/dependent-types.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dependent-types.cpp`
Purpose: simple dependent-type declaration test for references, arrays, and alias templates inside templates. Symbols are `U<T> = int&` and `f<T, Size>()` declarations `x1`-`x7`. Integration role: basic parser/Sema sanity for dependent object declarations; risk is low but it covers reference-without-initializer and incomplete array diagnostics in dependent code.
