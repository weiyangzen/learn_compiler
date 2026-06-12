# Research: sources/linux/lib/crypto/arm64/chacha.h

## Purpose

This header provides the arm64 acceleration layer for ChaCha and HChaCha. It selects NEON assembly when useful and falls back to generic C otherwise.

## Important APIs/Data Structures

It declares `chacha_block_xor_neon()`, `chacha_4block_xor_neon()`, and `hchacha_block_neon()`. The `have_neon` static key tracks ASIMD availability. Local helpers include `chacha_doneon()`, `hchacha_block_arch()`, `chacha_crypt_arch()`, and `chacha_mod_init_arch()`.

## Control Flow

`chacha_crypt_arch()` falls back to generic code if NEON is absent, the length is one block or less, or SIMD is unusable. Otherwise it enters `scoped_ksimd()` and calls `chacha_doneon()`, which processes up to five blocks per loop using the four-block assembly path and handles the final short segment with the one-block function. HChaCha dispatches similarly but without a length threshold.

## Dependencies

Dependencies include `<crypto/internal/simd.h>`, jump labels, `cpu_have_named_feature(ASIMD)`, `<asm/simd.h>`, and the generic ChaCha interfaces.

## Integration Points

The generic ChaCha library includes this architecture hook and calls `chacha_crypt_arch()`/`hchacha_block_arch()` when present. The assembly file provides the declared NEON symbols.

## Risks

The state counter update in `chacha_doneon()` must exactly match bytes processed. Using NEON for tiny inputs can regress performance, hence the threshold. SIMD availability checks are mandatory.

## Test and Build Signals

Signals include ChaCha and HChaCha vectors, lengths from 0 through multiple strides, counter wrap-adjacent tests, and runtime coverage of generic and NEON dispatch branches.
