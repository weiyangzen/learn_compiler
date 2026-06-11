# Research: sources/llvm-project/clang/test/CodeGen/X86/movbe-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/movbe-builtins.c`
Purpose: verifies MOVBE load/store intrinsics lower to plain unaligned loads/stores plus `llvm.bswap.*`. Important symbols are `_loadbe_i{16,32,64}` and `_storebe_i{16,32,64}` from `<immintrin.h>`, with 64-bit coverage gated by `__x86_64__`. Integration role: confirms these intrinsics are modeled as endian-converting memory ops rather than custom backend intrinsics. Risk/study note: alignment is intentionally `1`, which is ABI-relevant for codegen correctness.
