# Research: sources/llvm-project/clang/test/CodeGen/X86/ptwrite.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/ptwrite.c`
Purpose: verifies PTWRITE intrinsics lower correctly on i386/x86_64. Important symbols are `_ptwrite32` and `_ptwrite64`, checked against `llvm.x86.ptwrite32` and `llvm.x86.ptwrite64`, with 64-bit coverage gated by `__x86_64__`. Integration role: straightforward builtin mapping test with ABI-sized integer types from `<stdint.h>`. Risk/study note: only codegen shape is checked, not feature gating beyond the `+ptwrite` flag.
