# Research: sources/llvm-project/clang/test/Sema/aarch64-fp8-cast.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-fp8-cast.c`
Purpose: negative cast/bitcast coverage for new FP8 NEON vector types. Important symbols are `mfloat8x8_t`, `mfloat8x16_t`, integer/float vector types, `poly128_t`, pointers, scalars, and `struct S`, all used in invalid same-size or different-size conversions. Role: sema contract for how FP8 vectors participate in C casts; study note: the file distinguishes vector-to-vector size mismatch from vector-to-scalar invalidity.
