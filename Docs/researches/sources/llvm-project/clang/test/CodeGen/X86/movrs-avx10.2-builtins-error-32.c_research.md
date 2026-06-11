# Research: sources/llvm-project/clang/test/CodeGen/X86/movrs-avx10.2-builtins-error-32.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/movrs-avx10.2-builtins-error-32.c`
Purpose: negative i386 coverage for 128/256-bit AVX10.2 MOVRS intrinsics. Important symbols are `_mm*` and `_mm256*` `loadrs_epi{8,16,32,64}` families with mask/maskz variants, all expected to fail via implicit-int mismatch. Integration role: same header-availability guard as the 512-bit error file, but across narrower vector widths. Risk/study note: this shows the APIs are x86_64-only in the visible header configuration, not merely feature-flag dependent.
