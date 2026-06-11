# Research: sources/llvm-project/clang/test/CodeGen/ms-intrinsics-cpuid.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-intrinsics-cpuid.c`
Purpose: verifies `__cpuid` and `__cpuidex` lowering from `<intrin.h>`. Both x86 and x64 variants must emit inline asm returning `{eax, ebx, ecx, edx}` and then store into `cpuInfo[4]`; x64 must preserve RBX via `xchgq`. Integration role is builtin expansion with ABI-safe register handling; risk is callee-saved register corruption or output misordering.
