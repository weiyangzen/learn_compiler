# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512satcvtds-builtins-x64.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512satcvtds-builtins-x64.c`
- Purpose: positive lowering test for x86_64 AVX10.2 truncating conversions to signed/unsigned 64-bit integers.
- Configuration: x86_64-only, LLVM IR checks.
- Important symbols: scalar `_mm_cvtts_roundsd/ss_{si64,i64,u64}` lowering to `vcvttsd2*`/`vcvttss2*` intrinsics, plus vector `_mm512_cvtts_{pd,ps}_{epi64,epu64}` and `_round*` masked variants lowering to `vcvttpd2qqs/uqqs` and `vcvttps2qqs/uqqs`.
- Dependencies: `<immintrin.h>`, `<stddef.h>`, `_MM_FROUND_NO_EXC`.
- Integration role: verifies the real codegen path paired with the preceding x64 error test, including default, masked, maskz, and explicit-round entry points.
- Risks/study notes: the checks show that explicit `_round` APIs still lower to the same `.round` intrinsic family as non-round forms; only the immediate rounding mode differs.
