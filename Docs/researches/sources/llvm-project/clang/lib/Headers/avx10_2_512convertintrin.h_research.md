# Research: sources/llvm-project/clang/lib/Headers/avx10_2_512convertintrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2_512convertintrin.h`
- Purpose: AVX10.2 conversion header for 512-bit pack/unpack and format conversion among FP32, FP16, BF8, and HF8 representations, including bias/saturating variants.
- Symbols/configuration: enabled under `<immintrin.h>` and `__SSE2__`; all wrappers use `target("avx10.2")` with 512-bit minimum width.
- Dependencies/integration: built on a dense set of `__builtin_ia32_vcvt*` conversion builtins plus existing half/byte vector helpers such as `_mm512_setzero_ph`, `_mm256_setzero_si256`, and mask select intrinsics.
- Risks/study notes: mask widths vary by destination element count (`__mmask32` vs `__mmask64`), and the naming difference between `cvt` and `cvts` forms is important; this file is mainly a format-conversion contract, so study exact source/destination packing semantics.
