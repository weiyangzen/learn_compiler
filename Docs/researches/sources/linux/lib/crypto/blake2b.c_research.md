# Research: sources/linux/lib/crypto/blake2b.c

## Purpose

This file implements the generic BLAKE2b hash and PRF update/finalization logic for the kernel crypto library, with an optional architecture-specific compression override.

## Important APIs/Data Structures

Public exported functions are `blake2b_update(struct blake2b_ctx *ctx, const u8 *in, size_t inlen)` and `blake2b_final(struct blake2b_ctx *ctx, u8 *out)`. Internal pieces include `blake2b_sigma`, `blake2b_increment_counter()`, `blake2b_compress_generic()`, the `G` mixing macro, and `blake2b_set_lastblock()`. `struct blake2b_ctx` holds chaining state, counters, finalization flags, buffer, buffer length, and output length.

## Control Flow

`blake2b_update()` fills any partial buffer, compresses complete non-final blocks while leaving the last block buffered, and stores remaining input. `blake2b_final()` marks the last block, zero-pads the buffer, compresses with the actual final byte count, converts state words to little endian, copies `outlen` bytes to the caller, and wipes the context. Compression initializes the 16-word work vector, applies 12 rounds of BLAKE2b mixing, and xors the result into the chaining state.

## Dependencies

It depends on `<crypto/blake2b.h>`, kernel export/module APIs, string helpers, endian array helpers, `linux/unroll.h`, and optionally `$(SRCARCH)/blake2b.h` when `CONFIG_CRYPTO_LIB_BLAKE2B_ARCH` is enabled.

## Integration Points

Architecture headers may override `blake2b_compress` and define `blake2b_mod_init_arch()`. The exported update/final functions are consumed by kernel crypto users needing BLAKE2b.

## Risks

The update path must preserve the final block for finalization semantics. Counter increments, final flag setting, endian conversion, and context wipe are security-sensitive. Architecture overrides must match generic compression semantics exactly.

## Test and Build Signals

Signals include BLAKE2b known-answer tests for varied output lengths, empty and long messages, chunked update parity, module export resolution, optional architecture override builds, and DEBUG warnings staying silent for valid inputs.
