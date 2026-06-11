# Research: sources/llvm-project/clang/test/CodeGen/typedef_alignment_mismatch_warning.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/typedef_alignment_mismatch_warning.cpp`
Purpose: diagnostic coverage for alignment mismatch warnings when less-aligned objects are passed by pointer/reference or via `this`. Important symbols are `Aligned2Int`, `Aligned8Int`, the many local aligned structs, lambdas, operators, `new`, function pointers, and `memberFnAssignment`; risks are missing warning coverage on `this`, operators, packed members, and typedef-vs-using behavior.
