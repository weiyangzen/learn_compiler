# Research: sources/llvm-project/clang/lib/Headers/ppc_wrappers/emmintrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/emmintrin.h`
Purpose: large PowerPC compatibility implementation for SSE2 intrinsics, translating x86 vector APIs onto AltiVec/VSX. Important content includes typedefs for `__m128i/__m128d` and unaligned variants, hundreds of constructors/load-store/arithmetic/compare/conversion/bitwise/shuffle/packing/streaming/fence helpers, heavy use of `vec_*` intrinsics, some inline asm (`xvcvdpsxws`, `xvcvdpsp`, cache ops), and endian/ISA gates like `_ARCH_PWR8`, `_ARCH_PWR10`, `__LITTLE_ENDIAN__`. Dependencies are `<altivec.h>` and the PPC wrapper `<xmmintrin.h>`; integration-wise this is the core portability layer underpinning PPC versions of SSE2/SSE3/SSE4 wrapper stacks. Risks/study notes: semantic mismatches are explicitly acknowledged in comments, especially scalar-lane behavior, NaN/exception behavior, and MXCSR vs FPSCR differences; this file is ABI-relevant because it defines the vector types and many observable inline semantics.
