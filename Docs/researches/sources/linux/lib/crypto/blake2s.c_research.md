# Research: sources/linux/lib/crypto/blake2s.c

## Purpose

`blake2s.c` implements the generic BLAKE2s hash and PRF update/final path for the kernel crypto library, with optional replacement of the compression routine by an architecture implementation.

## Important APIs and Data Structures

- `struct blake2s_ctx` carries chaining state `h`, byte counters `t`, finalization flags `f`, the buffered partial block, buffer length, and output length.
- `blake2s_sigma[10][16]` is the message-word permutation schedule for the ten BLAKE2s rounds.
- `blake2s_update()` absorbs arbitrary-length input into full 64-byte blocks plus a retained tail.
- `blake2s_final()` pads the final block, emits `ctx->outlen` digest bytes, and clears the context.
- `blake2s_compress_generic()` is the portable compression function; `blake2s_compress` may be provided by `$(SRCARCH)/blake2s.h`.

## Control Flow

`blake2s_update()` first fills any existing partial block, compresses it when full, compresses all but the final remaining full block from direct input, then stores the leftover bytes in `ctx->buf`. `blake2s_final()` marks the last block, zero-pads the buffer, compresses with the final byte count increment, converts the chaining words to little endian, copies the requested digest length, and wipes the whole context.

Inside compression, each block increments the 64-bit counter, loads 16 little-endian message words, initializes the 16-word work vector from `ctx->h`, IV words, counters, and final flags, runs ten unrolled BLAKE2s rounds, then XORs the low/high halves back into the chaining state.

## Dependencies

The file depends on `<crypto/blake2s.h>` for context layout and constants, kernel endian helpers, `ror32()`, `memzero_explicit()`, `WARN_ON()`, export/module infrastructure, and optionally the architecture header selected by `CONFIG_CRYPTO_LIB_BLAKE2S_ARCH`.

## Integration Points

The exported `blake2s_update()` and `blake2s_final()` are consumed by higher-level BLAKE2s users and KUnit tests. Architecture code can override only the compression backend while preserving the common streaming and finalization semantics. Optional `blake2s_mod_init_arch()` runs as a `subsys_initcall` when the arch header defines it.

## Risks

Counter increments, final-block flagging, and retaining the last full block until finalization are correctness-sensitive. Digest output is taken after in-place endian conversion of `ctx->h`, so the context must not be reused after `blake2s_final()`. Any architecture compression replacement must match the generic counter increment contract, including the special final-block `inc` value.

## Test and Build Signals

Build signals include successful compilation with and without `CONFIG_CRYPTO_LIB_BLAKE2S_ARCH`. Runtime signals come from `sources/linux/lib/crypto/tests/blake2s_kunit.c` and its test vectors, plus warnings in debug builds if invalid compression increments or null final output are detected.
