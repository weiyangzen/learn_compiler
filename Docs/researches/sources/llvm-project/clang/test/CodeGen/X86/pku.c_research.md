# Research: sources/llvm-project/clang/test/CodeGen/X86/pku.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/pku.c`
Purpose: validates PKU intrinsics `_rdpkru_u32` and `_wrpkru` lower to `llvm.x86.rdpkru` and `llvm.x86.wrpkru`. Important configuration is `+pku` and `<immintrin.h>`. Integration role: simple builtin-to-intrinsic mapping coverage. Risk/study note: no checks for reserved-register conventions or side conditions are present.
