# Research: sources/llvm-project/clang/test/SemaCXX/type-traits-nonobject.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-traits-nonobject.cpp`
Purpose: verifies several type traits return false for non-object types. Important symbols: `void`, references, function types, and function references passed to `__is_pod`, `__is_trivially_copyable`, deprecated `__is_trivially_relocatable`, and `__builtin_is_cpp_trivially_relocatable`. Dependencies/integration: dual C++11/C++20 runs; also checks deprecation warnings on the older relocatability builtin. Risks/study notes: small truth-table test clarifying object-type preconditions.
