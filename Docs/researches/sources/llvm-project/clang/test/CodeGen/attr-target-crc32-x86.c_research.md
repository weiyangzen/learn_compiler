# Research: sources/llvm-project/clang/test/CodeGen/attr-target-crc32-x86.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-crc32-x86.c`
Purpose: checks x86 target feature parsing around `crc32`, `sse4.2`, and `general-regs-only`, including order-dependent feature combinations. Key symbols are `test1`..`test7` using intrinsics or SSE4.2 string-compare builtins, with checks on emitted intrinsic calls and resulting `"target-features"` strings. Integration is target attribute parsing feeding intrinsic availability and feature strings; risk is moderate due to exact feature canonicalization.
