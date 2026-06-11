# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx512.c

Source group: `group-006381-8742bf309511`
Grouped report: `Docs/researches/groups/group-006381-8742bf309511_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx512.c`
- Purpose: AVX-512-capable C/intrinsics backend for BLAKE3, covering single-block compression/XOF plus parallel `hash_many` and `xof_many` paths for widths 4, 8, and 16.
- Dependencies: Includes `blake3_impl.h` and `<immintrin.h>`. It relies on externally defined BLAKE3 constants/macros/functions visible by name here: `IV`, `MSG_SCHEDULE`, `BLAKE3_BLOCK_LEN`, `BLAKE3_OUT_LEN`, `BLAKE3_KEY_LEN`, `counter_low`, `counter_high`, and `load_block_words`.
- Helper layer: Thin wrappers `loadu_*`, `storeu_*`, `add_*`, `xor_*`, `set1_*`, and rotate helpers abstract over 128/256/512-bit widths. `_mm_shuffle_ps2` is a compatibility macro to shuffle integer vectors through float shuffle instructions in the 128-bit compression path.
- Single-input compression: `compress_pre` builds the 4-row BLAKE3 state for one block and executes the 7 rounds with explicit message permutations. `blake3_compress_xof_avx512` and `blake3_compress_in_place_avx512` finalize either XOF output or in-place chaining value update.
- Parallel hash paths: `blake3_hash4_avx512`, `blake3_hash8_avx512`, and `blake3_hash16_avx512` batch 4/8/16 independent inputs. Each path:
  - broadcasts the key into lane-parallel chaining vectors,
  - computes vectorized counters with optional increment masking,
  - transposes per-input message blocks into per-word SIMD vectors,
  - runs 7 rounds via `round_fn4`, `round_fn8`, or `round_fn16`,
  - XOR-folds the working state back into chaining values,
  - transposes results back to per-input output layout.
- Parallel XOF paths: `blake3_xof4_avx512`, `blake3_xof8_avx512`, and `blake3_xof16_avx512` reuse the same round machinery but broadcast one input block across multiple counters to emit consecutive output blocks.
- Dispatcher role: `blake3_hash_many_avx512` peels work in descending batch sizes 16, then 8, then 4, then scalar `hash_one_avx512`. `blake3_xof_many_avx512` does the same for output blocks. This file is therefore the high-throughput SIMD backend and also contains the scalar tail used when fewer than 4 inputs remain.
- Notable implementation details: `load_counters4/8/16` each use width-specific counter generation. `load_counters16` contains an explicit carry workaround note for broken GCC 5.4 behavior around `_mm512_cmp_epu32_mask`, which is important build-compatibility context. `transpose_vecs_128/256/512` and `transpose_msg_vecs4/8/16` are central to understanding lane layout.
- Risks: Heavy dependence on compiler intrinsic support and correct AVX-512 codegen. The 16-way path is especially subtle because it pads 8 state vectors to a 16x16 transpose matrix before storing lower halves. Counter generation and transpose correctness are the main audit hotspots; any mismatch breaks output ordering rather than obvious control flow.
- Study notes: Start with `blake3_hash_many_avx512` and `blake3_xof_many_avx512` to see batching policy, then study one representative width (`4`) before comparing the `8` and `16` generalizations. The core conceptual pieces are message transposition, vectorized counter creation, 7-round unrolled mixing, and output de-transposition.
