# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2ni-builtins.c

Source group: `group-005724-6e4ed013df16`
Grouped report: `Docs/researches/groups/group-005724-6e4ed013df16_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2ni-builtins.c`
- Purpose: tests AVX10.2 “neural/NI” builtin exposure, mixing genuinely new FP16 dot-product forms with AVX10.2 mask wrappers around older SSE4.1/AVX2 VNNI-style integer intrinsics.
- Important symbols:
  - FP16 VNNI: `_mm*_dpph_ps` -> `@llvm.x86.avx10.vdpphps.{128,256}` with mask/zero-mask `select`.
  - VMPSADBW: `_mm*_mpsadbw_epu8` -> `@llvm.x86.sse41.mpsadbw` / `@llvm.x86.avx2.mpsadbw`.
  - INT8 dot products: `_dpbssd`, `_dpbssds`, `_dpbsud`, `_dpbsuds`, `_dpbuud`, `_dpbuuds` -> AVX2 `vpdp*` intrinsics.
  - INT16 dot products: `_dpwsud`, `_dpwsuds`, `_dpwusd`, `_dpwusds`, `_dpwuud`, `_dpwuuds` -> AVX2 `vpdpw*` intrinsics.
- Dependencies/config: `<immintrin.h>`, `-target-feature +avx10.2`, both `x86_64` and `i686`.
- Integration role: documents that AVX10.2 frontend support often reuses existing LLVM intrinsics for underlying math, while Clang contributes the new masked wrapper surface.
- Risks: naming can be misleading because many tests validate AVX2/SSE intrinsics rather than new AVX10-specific backend ops. Unmasked integer VNNI forms are mostly absent, and there is no 512-bit coverage.
- Study notes: mask widths track accumulator lanes, not source element count, so dot-product wrappers end in `select <4 x i1>` or `<8 x i1>` even when the multiplicands are byte/word vectors.
