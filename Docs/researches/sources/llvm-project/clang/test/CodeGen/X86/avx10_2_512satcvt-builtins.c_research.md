# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512satcvt-builtins.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512satcvt-builtins.c`
- Purpose: lowering test for AVX10.2 saturating/narrow integer conversions from BF16, FP16, and FP32 into packed 8-bit integer formats.
- Configuration: x86_64 and i386, LLVM IR checks.
- Important symbols: `ipcvts*` and `ipcvtts*` families for signed/unsigned, rounded/non-rounded, truncating/non-truncating conversions from `__m512bh`, `__m512h`, and `__m512` into `__m512i`.
- Dependencies: `<immintrin.h>`, many AVX10 mask intrinsics such as `vcvtbf162ibs512`, `vcvtph2iubs512`, `vcvttps2ibs512`, `vcvttph2iubs512`.
- Integration role: covers frontend routing for a large family of saturating conversion APIs where opcode choice depends on source type, signedness, and rounding semantics.
- Risks/study notes: mask widths differ by source lane count, not destination byte count; the file is useful for comparing “rounded” vs “truncate” families because the intrinsic names differ only by inserted `tt`.
