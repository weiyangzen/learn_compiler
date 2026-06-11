# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_neon.c

Source group: `group-006383-559bf379b1db`
Grouped report: `Docs/researches/groups/group-006383-559bf379b1db_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_neon.c`
- Purpose: ARM NEON backend, primarily implementing 4-way parallel `blake3_hash_many_neon`, with portable fallbacks for single-input compression inside the leftover path.
- Important symbols/configuration: Enabled only under `#if BLAKE3_USE_NEON`. Defines NEON wrappers like `loadu_128`, `storeu_128`, `rot16_128`, `rot12_128`, `rot8_128`, `rot7_128`, plus higher-level helpers `round_fn4`, `transpose_vecs_128`, `transpose_msg_vecs4`, and `load_counters4`.
- Dependencies: Relies on `blake3_impl.h` for constants and prototypes, and `<arm_neon.h>` for vector intrinsics. `hash_one_neon` explicitly calls `blake3_compress_in_place_portable`, not a NEON compression routine.
- Integration role: Supplies the AArch64 SIMD path used by `blake3_dispatch.c` when `BLAKE3_USE_NEON == 1`. It accelerates `hash_many`, but not the standalone compression/XOF public APIs.
- Risks: The file contains explicit TODOs for `compress_neon` and `hash2_neon`, so NEON coverage is intentionally partial. `rot8_128` uses compiler-specific vector shuffle builtins for Clang/GCC and a slower fallback otherwise. Big-endian ARM is rejected at compile time.
- Study notes: `blake3_hash4_neon` is the key routine: it broadcasts the key, builds lane-wise counters, transposes four independent message streams into word-major vectors, performs 7 BLAKE3 rounds, then transposes back. The leftover handling shows the intended layering: SIMD for wide batches, portable scalar compression for tails.
