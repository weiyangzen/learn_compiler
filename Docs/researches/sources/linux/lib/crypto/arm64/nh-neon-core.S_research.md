# Research: sources/linux/lib/crypto/arm64/nh-neon-core.S

## Purpose

This file implements the arm64 NEON accelerated NH hash core, a vectorized universal hash used by higher-level crypto constructions.

## Important APIs/Data Structures

The exported entry point is `nh_neon(const u32 *key, const u8 *message, size_t message_len, __le64 hash[NH_NUM_PASSES])`. The `_nh_stride` macro loads message and key words, performs pairwise additions/multiplications, and accumulates the per-pass 64-bit hash lanes.

## Control Flow

The function initializes vector accumulators, processes the message in 64-byte strides when possible, and uses `_nh_stride` to update four NH passes in parallel. It then horizontally reduces vector accumulators and writes little-endian 64-bit hash outputs.

## Dependencies

It includes `<linux/linkage.h>` and requires arm64 ASIMD. The C header enforces a minimum message length and usable SIMD context.

## Integration Points

`sources/linux/lib/crypto/arm64/nh.h` declares this function and calls it from `nh_arch()` when ASIMD is available, the input is at least 64 bytes, and `may_use_simd()` succeeds.

## Risks

NH is sensitive to little-endian word interpretation, message-length assumptions, and accumulation width. The assembly assumes the wrapper’s length threshold and does not provide generic tail handling for all sizes.

## Test and Build Signals

Signals include NH known-answer tests, messages at and above the 64-byte threshold, generic parity tests, and dispatch tests confirming shorter messages fall back to C.
