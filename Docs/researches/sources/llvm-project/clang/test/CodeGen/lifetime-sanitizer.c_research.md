# Research: sources/llvm-project/clang/test/CodeGen/lifetime-sanitizer.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/lifetime-sanitizer.c`
Purpose: checks that lifetime markers are emitted at `-O0` only when certain sanitizers are enabled. `foo` has branch-local arrays `A[10]` and `A[20]`, and checks compare plain `-O0` against ASan/KASan/MSan/HWASan/MemTag builds. Dependencies are multiple sanitizer modes and disabled LLVM passes. Integration role: protects sanitizer-driven scope/lifetime instrumentation policy. Risk: lifetime markers are otherwise suppressed at `-O0`, so sanitizer exceptions are deliberate.
