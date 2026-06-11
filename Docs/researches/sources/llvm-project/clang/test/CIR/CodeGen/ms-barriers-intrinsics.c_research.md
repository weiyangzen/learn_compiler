# Research: sources/llvm-project/clang/test/CIR/CodeGen/ms-barriers-intrinsics.c

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/ms-barriers-intrinsics.c`
- Purpose: checks lowering of Microsoft barrier intrinsics to fence operations.
- Important symbols/configuration: `_ReadWriteBarrier`, `_ReadBarrier`, `_WriteBarrier` lower to single-thread `seq_cst` fences; `__faststorefence` lowers to system-scope `seq_cst` on `__x86_64__`.
- Dependencies/integration: depends on MS compatibility flags plus target architecture; CIR uses `cir.atomic.fence`, LLVM uses `fence`.
- Risks/study notes: scope selection is the key detail; `single_thread` versus system-wide fence changes semantics materially.
