# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse2.c

Source group: `group-006383-559bf379b1db`
Grouped report: `Docs/researches/groups/group-006383-559bf379b1db_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_sse2.c`
- Purpose: SSE2 intrinsic backend for x86, implementing single-block compression/XOF and 4-way parallel `hash_many`.
- Important symbols/configuration: `DEGREE 4`; vector helpers `loadu`, `storeu`, `addv`, `xorv`, `set1`, `set4`, and rotate helpers. Two algorithm layers are present: `compress_pre` for the single-input SSE2 compression path, and a separate 16-vector `round_fn`/transpose pipeline for `blake3_hash4_sse2`.
- Dependencies: Includes `blake3_impl.h` and `<immintrin.h>`. The counter loader `load_counters` uses signed-compare tricks to detect 32-bit carry in SIMD.
- Integration role: Provides the baseline x86 SIMD backend that dispatch can use for all public APIs when SSE2 is available and stronger backends are not selected. It also defines the structural model mirrored by the hand-written x86-64 Unix assembly version.
- Risks: SSE2 lacks later blend/permute conveniences, so the implementation uses many shuffle/unpack/emulated-blend tricks; those are hard to modify safely. There are two distinct compression formulations in one file, which increases maintenance burden. Tail correctness in `hash_many` depends on proper transition from 4-way SIMD to scalar `hash_one_sse2`.
- Study notes: The file splits into two concepts: a compact lane-wise compression function for single-block APIs, and a transposed 4-lane tree-hashing kernel for `hash_many`. The comments around `diagonalize` and message permutation are especially useful for understanding why the shuffle order differs from the scalar algorithm.
