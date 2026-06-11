# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx512_x86-64_unix.S

Source group: `group-006382-74b6d1e93c52`
Grouped report: `Docs/researches/groups/group-006382-74b6d1e93c52_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3_avx512_x86-64_unix.S`

- Purpose: hand-written x86-64 AVX-512 implementation of BLAKE3 fast paths for Unix-like targets. It defines four entrypoint families visible in this file: `blake3_hash_many_avx512`, `blake3_compress_in_place_avx512`, `blake3_compress_xof_avx512`, and `blake3_xof_many_avx512`, each also emitted with underscore-prefixed aliases for Mach-O compatibility.
- Configuration and ABI details:
  - Guarded by `#if defined(__x86_64__)`.
  - Uses `llvm_blake3_prefix.h`.
  - Emits `.note.GNU-stack` on ELF and optional CET `_CET_ENDBR` prologue support.
  - Uses `HIDDEN` plus `.global` to export symbols but keep them hidden from normal external linkage.
  - Switches between `.text`/`.section .text` and `.static_data`/`.rodata` for Apple vs non-Apple assemblers.
- Important symbols:
  - `blake3_hash_many_avx512`: main batched hash routine. It builds vectorized counters from `ADD0`, `ADD1`, `ADD16`, loads flags from stack-passed bytes, processes up to 16 inputs at once with ZMM registers, then falls back to 8/4/2/1-lane tails using YMM/XMM paths.
  - `blake3_compress_in_place_avx512`: single-block compression that overwrites the input chaining value at `[rdi]`.
  - `blake3_compress_xof_avx512`: same compression core but writes 64 bytes of XOF output to `[r9]`, including both low and high halves of the state xor.
  - `blake3_xof_many_avx512`: batched XOF generator; has a scalar path for `<=1` output, then 16/8/4/2/1-way vectorized paths.
  - Data tables/constants: `INDEX0`, `INDEX1` for lane permutation; `ADD0`, `ADD1`, `ADD16` for counter increments; `BLAKE3_BLOCK_LEN` and `BLAKE3_IV[_0.._3]`.
- Dependencies and integration role:
  - Depends on AVX-512F/VL/BW/DQ-style functionality visible via `zmm`, mask registers `k1-k4`, `vpermt2d`, `vpermi2d`, `vpblendmd`, `vinserti32x4`, etc.
  - Integrates as the highest-throughput backend for LLVM’s bundled BLAKE3 support on Unix x86-64, likely selected by higher-level CPU feature dispatch elsewhere.
  - The routines expect external code to provide pointer arrays, block/state buffers, counters, flags, and output storage in the exact calling convention implied by register/stack usage here.
- Risks:
  - Extremely duplication-heavy; correctness depends on many manually unrolled rounds and lane shuffles. Small edits are high risk.
  - ABI sensitivity is high: the code reads several byte flags from fixed stack offsets after local stack realignment.
  - CPU-feature assumptions are strict; executing on unsupported hardware would fault unless dispatch is correct.
  - `vzeroupper` is used on the big batched path exit, but not on every smaller helper; callers and dispatch need to tolerate mixed-width vector usage.
- Study notes:
  - The core round structure repeats the BLAKE3/BLAKE2s G-mixing pattern with rotates `16/12/8/7`.
  - The big routines are easiest to understand in phases: counter setup, message transpose/gather, 7-round compression loop, output transpose/scatter, counter increment, tail handling.
  - `hash_many` outputs 32-byte chaining values in batches; `compress_xof`/`xof_many` emit 64-byte extended output blocks.
