# Research: sources/llvm-project/clang/test/CodeGenCXX/header-unit-friend-within-class-linkage.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/header-unit-friend-within-class-linkage.cpp`
- Purpose: ensures a friend function defined inside a class in a C++20 header unit remains implicitly inline.
- Important symbols/config: split-file test with `foo.h` header unit, friend `getFooValue(foo)` defined in-class, `user.cpp` imports header unit and calls it.
- Dependencies/integration: header-unit pipeline (`-emit-header-unit`, `-fmodule-file=`); checks emitted linkage is `linkonce_odr`.
- Risks/study notes: module/header-unit linkage regression; important for ODR and duplicate-definition behavior across importers.
