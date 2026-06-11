# Research: sources/llvm-project/clang/test/CIR/CodeGen/expressions.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/expressions.cpp`
Tiny regression for parenthesized lvalue expressions: `(a) = 1` must still lower as a store to the parameter slot. This is a pure expression-category check with little ABI surface.
