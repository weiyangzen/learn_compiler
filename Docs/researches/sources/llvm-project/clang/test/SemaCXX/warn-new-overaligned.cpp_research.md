# Research: sources/llvm-project/clang/test/SemaCXX/warn-new-overaligned.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-new-overaligned.cpp`
Purpose: main `-Wover-aligned` coverage for stack vs heap creation of 256-byte-aligned classes across pre-C++17 and C++17 modes. It also mixes class-specific `operator new` / `new[]` returning null to test interaction with separate allocation diagnostics; integration spans alignment requirements, allocator selection, and versioned language rules.
