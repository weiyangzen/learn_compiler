# Research: sources/llvm-project/clang/test/CodeGen/2002-02-18-StaticData.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-02-18-StaticData.c`
Purpose: smoke test for static/global data initializers including pointer arrays. Important symbols are globals `FOO`, `BAR`, `XX`, `procnames`, and `Data[] = { &FOO, &BAR, &XX };`; integration role is constant-data emission; risk is pointer initializer lowering.
