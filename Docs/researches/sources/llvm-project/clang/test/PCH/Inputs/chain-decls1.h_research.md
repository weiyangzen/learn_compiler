# Research: sources/llvm-project/clang/test/PCH/Inputs/chain-decls1.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/chain-decls1.h`
Purpose: first half of a chained-PCH declaration merge test. Important symbols are declarations for `f`, `two`, overloaded/redeclared `many`, forward `struct many`, and plain `noret`. Dependencies/integration: chained AST merging across later headers. Risk/study note: intentionally leaves some declarations incomplete so the second header can refine them.
