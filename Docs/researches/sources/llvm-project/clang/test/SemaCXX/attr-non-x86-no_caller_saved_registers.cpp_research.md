# Research: sources/llvm-project/clang/test/SemaCXX/attr-non-x86-no_caller_saved_registers.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-non-x86-no_caller_saved_registers.cpp`
Purpose: on `armv7-unknown-linux-gnueabi`, confirm `no_caller_saved_registers` is treated as unknown and ignored everywhere it appears. This is target-gating coverage; the main study note is that the same spelling is meaningful on x86 but intentionally downgrades to warnings here.
