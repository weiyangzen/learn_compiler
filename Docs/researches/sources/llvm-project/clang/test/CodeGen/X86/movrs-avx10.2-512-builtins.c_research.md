# Research: sources/llvm-project/clang/test/CodeGen/X86/movrs-avx10.2-512-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/movrs-avx10.2-512-builtins.c`
Purpose: positive x86_64 lowering test for 512-bit AVX10.2 MOVRS intrinsics. Important symbols are `_mm512_loadrs_epi{8,16,32,64}` and masked/maskz forms lowering to `llvm.x86.avx10.vmovrs{b,w,d,q}512` plus `select`-based mask blending and zero-init paths. Integration role: checks Clang header wrappers synthesize masked semantics in IR instead of relying on separate masked backend intrinsics. Risk/study note: maskz cases explicitly verify zero-vector materialization, which is part of the API contract.
