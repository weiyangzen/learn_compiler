# Research: sources/llvm-project/clang/test/CodeGen/alloc-token-nonlibcalls.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alloc-token-nonlibcalls.c`
Purpose: checks alloc-token instrumentation for non-libcall allocators when extended mode is enabled, both before and after lowering. Important symbols/config: `custom_malloc`, `__kmalloc`, `CHECK-CODEGEN` vs `CHECK-LOWER`, and metadata `!{!"int", i1 false}`; integration is sanitizer support beyond libc allocation names. Risks/study notes: policy depends on extended mode, so changing defaults or recognizing nonstandard allocators too broadly would break this contract.
