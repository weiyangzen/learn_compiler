# Research: sources/llvm-project/clang/test/Analysis/diagnostics/undef-value-param.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/undef-value-param.c`
Tests undefined-value propagation through out parameters and parent regions. It covers pointers, arrays, structs, struct-held pointers, and partial writes, with the analyzer expected to note both the callee call/return and the specific unwritten region used later.
