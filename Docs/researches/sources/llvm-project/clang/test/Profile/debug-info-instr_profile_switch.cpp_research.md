# Research: sources/llvm-project/clang/test/Profile/debug-info-instr_profile_switch.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/debug-info-instr_profile_switch.cpp`
Purpose: checks that injected profile counter increments inside `switch` cases get line-0/block-scope debug locations instead of misleading user source locations. Important symbols are `main`, `@__profc_main`, and metadata nodes `![[CTR_LOC]]`, `![[BLOCK_SCOPE]]`. Integration role: debug-info quality test for profiling instrumentation. Study note: this is about debugger/source attribution correctness, not profiling semantics.
