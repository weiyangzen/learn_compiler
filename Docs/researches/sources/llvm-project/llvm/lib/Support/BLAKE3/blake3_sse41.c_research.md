# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41.c

Source group: `group-006384-eaaacf607edc`
Grouped report: `Docs/researches/groups/group-006384-eaaacf607edc_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse41.c`
Purpose: SSE4.1 intrinsic implementation of BLAKE3 compression and multi-input hashing. This is a readable, portable SIMD backend that also serves as a strong reference for the hand-written assembly variants.

Important symbols/configuration:
- `DEGREE 4`: the SIMD width for `hash_many`.
- Small helpers: `loadu`, `storeu`, `addv`, `xorv`, `set1`, `set4`, `rot16`, `rot12`, `rot8`, `rot7`.
- Core mixing helpers: `g1`, `g2`, `diagonalize`, `undiagonalize`.
- `compress_pre`: builds the four working rows and executes the 7-round single-block compression schedule.
- Public API: `blake3_compress_in_place_sse41`, `blake3_compress_xof_sse41`, `blake3_hash_many_sse41`.
- Parallel helpers: `round_fn`, `transpose_vecs`, `transpose_msg_vecs`, `load_counters`, `blake3_hash4_sse41`, `hash_one_sse41`.

Dependencies:
- `blake3_impl.h` for `IV`, `MSG_SCHEDULE`, `BLAKE3_*` sizes, `counter_low/high`, and `INLINE`.
- `<immintrin.h>` for SSE4.1 intrinsics such as `_mm_shuffle_epi8`, `_mm_blend_epi16`, and `_mm_insert`-style behavior via intrinsics.
- `memcpy` is used for CV/key copying in `hash_one_sse41`.

Integration role:
- Provides the SSE4.1 backend used for both single compression and batched hashing.
- `blake3_hash_many_sse41` hashes in groups of four and falls back to scalar-with-SIMD-compress for leftovers.
- `blake3_hash4_sse41` keeps four chaining values in transposed SIMD lanes and updates counters vectorially.

Risks:
- Correctness depends on exact agreement between intrinsic shuffle/blend patterns and the BLAKE3 message schedule.
- `load_counters` uses signed compare tricks for 64-bit carry propagation across 32-bit SIMD lanes; this is compact but non-obvious.
- `compress_pre` and `round_fn` encode the 7-round schedule differently; keeping them consistent matters.
- The implementation assumes SSE4.1 availability, especially for byte-shuffle and blend-heavy rotations/permutations.

Study notes:
- `compress_pre` is the best entry point for understanding the assembly files: the rounds are laid out explicitly and use the same state-machine structure.
- `round_fn` is the 4-way “message-schedule indexed” form used by `hash_many`; `compress_pre` is the single-block form.
- `transpose_msg_vecs` and `transpose_vecs` are the key to turning four independent byte streams into lane-parallel message words.
