# Research: sources/llvm-project/clang/test/SemaCXX/overload-bitint.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/overload-bitint.cpp`
Regression ensuring `_BitInt(N)` participates in builtin operator overload sets, including comparisons, arithmetic, shifts, bitwise ops, unary ops, and defaulted comparison operators. `S` converts to `_BitInt(12)`; `A` checks generated comparisons also compile. Integration is builtin operator candidate construction for newer scalar types.
