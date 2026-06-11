# Research: sources/llvm-project/clang/test/PCH/Inputs/chain-decls2.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/chain-decls2.h`
Purpose: second half of the declaration merge fixture. Important symbols are `g`, `struct two`, `one`, `struct three`, another pair of `many` declarations ending with a definition, and `noret` gaining `__attribute__((noreturn))`. Dependencies/integration: validates attribute and completeness updates in chained PCHs. Risk/study note: `noreturn` refinement is a good check that redeclaration merging preserves function properties.
