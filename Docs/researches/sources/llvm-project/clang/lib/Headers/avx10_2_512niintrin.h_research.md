# Research: sources/llvm-project/clang/lib/Headers/avx10_2_512niintrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2_512niintrin.h`
- Purpose: AVX10.2 “new instructions” header covering VNNI FP16 dot-product, VMPSADBW, and multiple INT8/INT16 dot-product-accumulate families.
- Symbols/configuration: enabled via `<immintrin.h>` and `__SSE2__`; `__DEFAULT_FN_ATTRS` targets `"avx10.2"` with 512-bit minimum width.
- Dependencies/integration: implemented as thin wrappers over `vpdp*`, `vdpphps512`, and `mpsadbw512` builtins; integrates with the normal `__m512/__m512h/__m512i` and mask ecosystem.
- Risks/study notes: masked “z” forms still take the accumulator input because the underlying dot-product semantics start from that accumulator before final masking; for users, the signed/unsigned suffix matrix is the main thing to track carefully.
