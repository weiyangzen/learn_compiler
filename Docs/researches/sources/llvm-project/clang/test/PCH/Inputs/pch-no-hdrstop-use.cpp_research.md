# Research: sources/llvm-project/clang/test/PCH/Inputs/pch-no-hdrstop-use.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/pch-no-hdrstop-use.cpp`
Purpose: simpler hdrstop consumer without AST dump assertions. Important symbols are same includes, `bar`, `pch`, and `main()`. Dependencies/integration: verifies runtime-use correctness when PCH is built through hdrstop. Risk/study note: useful baseline against the more inspection-heavy sibling.
