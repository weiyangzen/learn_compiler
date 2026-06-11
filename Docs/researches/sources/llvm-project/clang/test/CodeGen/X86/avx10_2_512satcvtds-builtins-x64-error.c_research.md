# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512satcvtds-builtins-x64-error.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512satcvtds-builtins-x64-error.c`
- Purpose: negative test for invalid rounding arguments on x86_64-only AVX10.2 scalar/vector truncating conversion builtins producing 64-bit integer results.
- Configuration: x86_64 `-verify`.
- Important symbols: scalar `_mm_cvtts_round{sd,ss}_{si64,i64,u64}` and vector `_mm512_cvtts_round{pd,ps}_{epi64,epu64}` plus masked forms, all using invalid literal `22`.
- Dependencies: `<immintrin.h>`, `<stddef.h>`.
- Integration role: x64 counterpart to the 32-bit error suite, guarding overloads that only exist when 64-bit integer results are legal in the target ABI.
- Risks/study notes: several scalar helper names are very similar; this file is mainly valuable as API-surface validation rather than lowering behavior.
