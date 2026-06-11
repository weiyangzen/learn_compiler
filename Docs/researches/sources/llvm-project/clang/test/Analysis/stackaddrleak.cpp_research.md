# Research: sources/llvm-project/clang/test/Analysis/stackaddrleak.cpp

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/stackaddrleak.cpp`
Purpose: C++ regression for returning a lambda-wrapping local capture through an inline-storage callable type. Important symbols are placement `operator new`, `myfunction::storage_t`, templated constructor, and `create_func()`. Integration role is detecting that captured stack state escapes both via the returned callable and via temporary-object wording.
