# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512satcvtds-builtins-errors.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512satcvtds-builtins-errors.c`
- Purpose: negative test for invalid rounding arguments on 32-bit-target AVX10.2 scalar/vector truncating conversion builtins to 32-bit integer results.
- Configuration: i386-only `-verify` test.
- Important symbols: `_mm512_cvtts_roundpd_epi32/epu32`, `_mm512_cvtts_roundps_epi32/epu32`, and masked/maskz variants, all invoked with invalid rounding literal `22`.
- Dependencies: `<immintrin.h>`, `<stddef.h>`.
- Integration role: ensures frontend constant-argument validation works for the 32-bit result-width subset of new AVX10.2 conversion builtins.
- Risks/study notes: compact reference for which overloads exist on 32-bit targets and that they all share the same diagnostic surface.
