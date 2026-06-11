# Research: sources/llvm-project/clang/lib/Headers/avx10_2_512satcvtdsintrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2_512satcvtdsintrin.h`
- Purpose: AVX10.2 saturating/truncating conversion header for FP32/FP64 to signed/unsigned 32-bit and 64-bit integers.
- Symbols/configuration: defines `__DEFAULT_FN_ATTRS` with `target("avx10.2")` and 512-bit minimum width; exposes default-rounding inline wrappers plus explicit-rounding macros.
- Dependencies/integration: built on `vcvtt*...round_mask` builtins and surrounding zero/undefined vector helpers; lane counts determine return widths, e.g. 8 doubles map to `__m256i` for 32-bit outputs but `__m512i` for 64-bit outputs.
- Risks/study notes: the `cvtts` naming indicates truncating conversion semantics; the float-to-64-bit 512 APIs accept `__m256` because there are only 8 FP32 lanes consumed, which is easy to misuse if reading only the header name.
