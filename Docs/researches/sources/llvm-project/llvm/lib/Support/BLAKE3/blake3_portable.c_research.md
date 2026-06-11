# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_portable.c

Source group: `group-006383-559bf379b1db`
Grouped report: `Docs/researches/groups/group-006383-559bf379b1db_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_portable.c`
- Purpose: Scalar reference-style implementation of BLAKE3 compression, XOF block generation, and generic `hash_many` fallback.
- Important symbols/configuration: Core helpers are `rotr32`, `g`, `round_fn`, and `compress_pre`. Public portable entry points are `blake3_compress_in_place_portable`, `blake3_compress_xof_portable`, and `blake3_hash_many_portable`; `hash_one_portable` is the single-input worker.
- Dependencies: Uses only `blake3_impl.h` helpers/constants and standard `memcpy`.
- Integration role: This is the correctness baseline and final fallback behind all dispatch decisions. Other SIMD/assembly backends mirror its state layout and round ordering.
- Risks: It is simple but performance-critical for unsupported CPUs and for backend fallbacks. The code manually expands block-word loads and state writes, so changes to ordering would silently break algorithm compatibility. It assumes little-endian decoding through `load32`/`store32`.
- Study notes: `compress_pre` is the cleanest place to understand the algorithm: load message words, initialize the 16-word state with CV/IV/counter/len/flags, run 7 scheduled rounds. `compress_in_place` and `compress_xof` differ only in how they fold/output the final state.
