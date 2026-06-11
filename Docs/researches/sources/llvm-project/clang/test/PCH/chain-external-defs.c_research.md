# Research: sources/llvm-project/clang/test/PCH/chain-external-defs.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/chain-external-defs.c`
Purpose: checks chained PCH emission of tentative definitions, completed arrays, and structs into LLVM IR without duplicates. Important symbols are globals `x2`, `y2`, `incomplete_array2`, `incomplete_array3`, and later `struct S` definition; `FileCheck` prefixes verify one emission each and absence of `z`. Dependencies/integration: external definition tracking across chained ASTs and CodeGen. Risk/study note: duplication and incomplete-array completion are classic AST-file emission hazards.
