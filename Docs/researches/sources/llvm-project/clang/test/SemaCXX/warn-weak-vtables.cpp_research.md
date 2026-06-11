# Research: sources/llvm-project/clang/test/SemaCXX/warn-weak-vtables.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-weak-vtables.cpp`
ABI-facing warning test for weak vtable emission. It checks Itanium behavior, suppression on MS ABI, deprecated flag parsing for `-Wweak-template-vtables`, explicit template specializations, and named-module-unit suppression. Study note: the warning is about missing out-of-line virtual definitions, not about virtual dispatch correctness.
