# Research: sources/llvm-project/clang/test/CodeGen/address-sanitizer-and-array-cookie.cpp

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/address-sanitizer-and-array-cookie.cpp`
Purpose: checks ASan handling of C++ array cookies for `new[]`/`delete[]`, including `nothrow`, placement new, and a flag that forces poisoning for all array new overloads. Important symbols/config: `CallNew`, `CallNewNoThrow`, `CallDelete`, `CallPlacementNew`, `CallNewWithArgs`, `__asan_poison_cxx_array_cookie`, `__asan_load_cxx_array_cookie`, and `-fsanitize-address-poison-custom-array-cookie`; integration role is validating frontend selection of ASan runtime hooks around array allocation/deallocation. Risks/study notes: overload classification is subtle, and placement/custom-arg new must not be over-instrumented unless the explicit poison-all flag is enabled.
