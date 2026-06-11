# Research: sources/llvm-project/clang/test/Analysis/test-include-cpp.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/test-include-cpp.cpp`
Purpose: verifies analyzer diagnostics still work correctly through included C++ declarations/definitions. The file defines `TestIncludeClass::test1` and `test2`, both null-dereferencing after including the class declaration header. Integration role: simple include/ODR-style plumbing test for member and static member definitions outside the header. Dependency is the paired header in the prompt.
