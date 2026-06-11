# Research: sources/llvm-project/clang/test/CodeGen/union-init2.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/union-init2.c`
Purpose: covers union initialization edge cases: self-pointer initialization, zero-init of array-vs-scalar union storage, and a C++ union containing an empty struct. Symbols `r`, `y`, and `foo`; risk is emitting illegal or nonsensical constants for empty/union initializers.
