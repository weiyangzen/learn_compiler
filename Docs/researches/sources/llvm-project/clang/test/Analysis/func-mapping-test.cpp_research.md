# Research: sources/llvm-project/clang/test/Analysis/func-mapping-test.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/func-mapping-test.cpp`
- Purpose: tests `clang_extdef_map` symbol collection from source and AST files.
- Important symbols: exported function `f`, globals `x`, `s`, `sf`, `arr`, `u`, static data member `SStatic::a`, lambda conversion operators in `G`.
- Integration/risk notes: validates which definitions are externally mapped in C++ linkage terms and that anonymous/static cases do not crash or over-collect.
