# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx2.c

Source group: `group-006380-356297037217`
Grouped report: `Docs/researches/groups/group-006380-356297037217_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx2.c`
- Purpose: AVX2 vectorized backend for BLAKE3 `hash_many`, processing up to 8 independent inputs in parallel.
- Important symbols: vector helpers `loadu`, `storeu`, `addv`, `xorv`, `rot16/12/8/7`; `round_fn` implements one BLAKE3 round over transposed message vectors; `transpose_vecs`/`transpose_msg_vecs` reorganize lane layout; `load_counters` materializes per-lane counters; `blake3_hash8_avx2` is the 8-way kernel; `blake3_hash_many_avx2` loops over groups of 8 and falls back to SSE4.1 or portable code for leftovers.
- Dependencies/configuration: includes `<immintrin.h>` and `blake3_impl.h`; compile-time fallback path depends on `BLAKE3_NO_SSE41`.
- Integration role: high-performance SIMD implementation used by the dispatcher/build system when AVX2 is available.
- Risks: the code is performance-tuned and nontrivial to reason about; correctness depends on exact lane transposition and message scheduling. `load_counters` uses signed-compare tricks to emulate 64-bit counter carry propagation across 32-bit lanes. Tail handling depends on a different backend, so cross-backend consistency matters.
- Study notes: compare `round_fn` against the portable compression logic and focus on the transpose helpers first; once the lane layout is clear, the rest is mostly a vectorized restatement of the same round structure.
