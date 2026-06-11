# Research: sources/llvm-project/clang/test/Modules/stddef.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/stddef.cpp`
Purpose: regression for `stddef.h` as a textual header plus builtin submodules, especially around `NULL` and `size_t` with and without local submodule visibility. Important symbols are `pointer`, `size`, `#undef NULL`, re-include of `<stddef.h>`, and failing `anotherPointer = NULL`. Integration role is showing why `stddef.h` must stay textual while its providers live in explicit submodules.
