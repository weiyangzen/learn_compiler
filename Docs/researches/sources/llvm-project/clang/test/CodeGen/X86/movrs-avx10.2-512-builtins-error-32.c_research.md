# Research: sources/llvm-project/clang/test/CodeGen/X86/movrs-avx10.2-512-builtins-error-32.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/movrs-avx10.2-512-builtins-error-32.c`
Purpose: negative 32-bit test for AVX10.2 512-bit MOVRS intrinsics when declarations are unavailable/incompatible. Important symbols are `_mm512_{,mask_,maskz_}loadrs_epi{8,16,32,64}` and the expected “returning `int`” type errors. Integration role: verifies header gating on i386 prevents silently exposing unsupported wide-vector APIs. Risk/study note: the `-Wno-implicit-function-declaration` flag is key; it forces implicit-int fallback so the diagnostic proves the declaration was absent.
