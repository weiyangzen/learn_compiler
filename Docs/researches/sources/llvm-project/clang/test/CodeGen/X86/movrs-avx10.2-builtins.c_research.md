# Research: sources/llvm-project/clang/test/CodeGen/X86/movrs-avx10.2-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/movrs-avx10.2-builtins.c`
Purpose: positive x86_64 lowering test for 128-bit and 256-bit AVX10.2 MOVRS intrinsics. Important symbols are `_mm{,256}_{,mask_,maskz_}loadrs_epi{8,16,32,64}`, checked against `llvm.x86.avx10.vmovrs{b,w,d,q}{128,256}` plus `select` masks and zeroed temporaries. Integration role: mirrors the 512-bit file and confirms consistent lowering across vector widths and mask element sizes. Risk/study note: mask widths vary by element size and are part of the ABI surface being tested.
