# Research: sources/llvm-project/clang/test/CodeGenCXX/strict-vtable-pointers.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/strict-vtable-pointers.cpp`
Main stress test for `-fstrict-vtable-pointers`, spanning constructors, destructors, placement new, unions, pointer comparisons, member access, casts to/from `void*` or integers, incomplete types, and required module flags. Important symbols include `llvm.launder.invariant.group`, `llvm.strip.invariant.group`, many dynamic/static class hierarchies, and numerous call sites that should or should not get barriers. This is high-value integration coverage because both over-insertion and under-insertion can cause either missed optimization or unsound devirtualization.
