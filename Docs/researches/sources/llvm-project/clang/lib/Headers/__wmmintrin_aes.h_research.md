# Research: sources/llvm-project/clang/lib/Headers/__wmmintrin_aes.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/__wmmintrin_aes.h`
- Purpose: exposes AES-NI intrinsics for 128-bit AES round operations and key generation.
- Important symbols/config: `__DEFAULT_FN_ATTRS` adds `__target__("aes")` and `__min_vector_width__(128)`; functions `_mm_aesenc_si128`, `_mm_aesenclast_si128`, `_mm_aesdec_si128`, `_mm_aesdeclast_si128`, `_mm_aesimc_si128`; macro `_mm_aeskeygenassist_si128`.
- Dependencies/integration: must be included through `<wmmintrin.h>`; wrappers map directly to `__builtin_ia32_*` operations on `__m128i` / `__v2di`.
- Risks/study notes: instruction selection depends on target attributes embedded in the inline definitions; `_mm_aeskeygenassist_si128` is a macro because the immediate operand must stay compile-time constant.
