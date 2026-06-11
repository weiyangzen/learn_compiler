# Research: sources/llvm-project/clang/test/SemaCXX/warn-sign-conversion-cpp11.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-sign-conversion-cpp11.cpp`
Purpose: small C++11 test for `-Wsign-conversion` involving forward-declared enums with explicit underlying types. It verifies that incomplete enum definitions still use the declared underlying type for signedness reasoning.
