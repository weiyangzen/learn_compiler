# Research: sources/linux/lib/crypto/arm64/sha256-ce.S

## Purpose

This file implements arm64 SHA-224/SHA-256 acceleration using SHA2 Crypto Extension instructions, plus a specialized two-buffer final-update helper.

## Important APIs/Data Structures

The exported functions are `sha256_ce_transform(struct sha256_block_state *state, const u8 *data, size_t nblocks)` and `sha256_ce_finup2x(const struct __sha256_ctx *ctx, const u8 *data1, const u8 *data2, int len, u8 out1[SHA256_DIGEST_SIZE], u8 out2[SHA256_DIGEST_SIZE])`. It uses `.Lsha256_rcon`, message vectors, digest vectors, and structure offsets for `__sha256_ctx`.

## Control Flow

`sha256_ce_transform()` loops over blocks, byte-swaps input, applies 64 SHA-256 hardware rounds with schedule updates, and stores the updated state. `sha256_ce_finup2x()` loads one partial context and two equal-length suffixes, processes two messages in parallel through padding/finalization logic, and writes two digests.

## Dependencies

It depends on `<linux/linkage.h>`, `<asm/assembler.h>`, arm64 SHA2 instructions, and the exact `struct __sha256_ctx` layout asserted in `sha256.h`.

## Integration Points

`sources/linux/lib/crypto/arm64/sha256.h` dispatches normal block compression and the `sha256_finup_2x_arch()` optimization to these functions when `have_ce` is enabled.

## Risks

The two-buffer helper depends on hard-coded context offsets and input length constraints. Padding, bytecount accounting, and KMSAN output initialization must stay aligned with the C wrapper.

## Test and Build Signals

Signals include SHA-224/SHA-256 known-answer tests, `finup_2x` tests for boundary lengths, KMSAN-clean output buffers, and fallback parity when `len` is too short or too large.
