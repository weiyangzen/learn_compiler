# Research: sources/llvm-project/clang/test/Modules/Inputs/redecl-found-building-chains/d.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-found-building-chains/d.h`
Includes `a.h`, redeclares `A`, includes `b.h`, redeclares, includes `c.h`, redeclares again. Role is canonical-decl/definition discovery regression.
