# Research: sources/llvm-project/clang/test/CodeGen/asan-globals-odr.cpp

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asan-globals-odr.cpp`
Purpose: validates ODR-indicator behavior and aliasing strategy for ASan globals across flag combinations and Windows/Linux differences. Important symbols are `global`, the optional `__odr_asan_gen_*` indicator, metadata global `@0`, and optional private alias `@1`. Integration role is ASan ODR violation support in IRGen; risks are mismatching metadata shape, emitting aliases on unsupported platforms, or ignoring last-flag-wins semantics.
