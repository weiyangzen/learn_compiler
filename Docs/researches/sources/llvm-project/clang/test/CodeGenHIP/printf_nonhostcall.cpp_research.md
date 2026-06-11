# Research: sources/llvm-project/clang/test/CodeGenHIP/printf_nonhostcall.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHIP/printf_nonhostcall.cpp`
- Purpose: tests buffered `printf` lowering (`-mprintf-kind=buffered`) including strict-FP mode.
- Key items: `foo1`..`foo4`, globals of many numeric types including `_Float16`, `__bf16`, `_BitInt`, shared/local pointers; checks `__printf_alloc` buffer sizing and serialized payload layout.
- Role/risk/study: this is effectively ABI documentation for the buffered printf packet format. Risk surface includes size/alignment accounting and promotion rules for uncommon types.
