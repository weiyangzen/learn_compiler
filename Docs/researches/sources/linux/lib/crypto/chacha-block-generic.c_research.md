# Research: sources/linux/lib/crypto/chacha-block-generic.c

## Purpose

`chacha-block-generic.c` implements the portable ChaCha and HChaCha block functions used by the ChaCha stream cipher and XChaCha key derivation.

## Important APIs and Data Structures

- `struct chacha_state` is the 16-word ChaCha state matrix.
- `chacha_permute()` performs the 12- or 20-round ChaCha quarter-round schedule over the state words.
- `chacha_block_generic()` emits one 64-byte keystream block and increments word 12 as the block counter.
- `hchacha_block_generic()` emits the eight HChaCha output words used to derive XChaCha subkeys.

## Control Flow

The block path copies the input state, runs `chacha_permute()`, adds each permuted word to the corresponding original state word, stores the result as little-endian bytes, increments the caller's block counter, and wipes the temporary state. The HChaCha path copies the state, permutes it, copies words 0..3 and 12..15 to the output, then wipes the temporary state without doing the final feed-forward addition.

## Dependencies

The file depends on `<crypto/chacha.h>` for constants and state layout, `rol32()`, unaligned little-endian stores, `WARN_ON_ONCE()`, and export infrastructure. It uses `chacha_zeroize_state()` from the ChaCha API to clear temporaries.

## Integration Points

`chacha_block_generic()` and `hchacha_block_generic()` are exported fallback primitives. `chacha.c` wraps them or architecture-specific replacements behind `chacha_crypt()` and `hchacha_block()`. `chacha20poly1305.c` also relies on HChaCha through the public wrapper for XChaCha.

## Risks

The allowed round count whitelist is a warning, not an error path, so callers remain responsible for passing 12 or 20 rounds. Only state word 12 is incremented, matching the 32-bit block counter used by this library; protocols needing larger counters must initialize state appropriately. Endianness handling is split: callers provide CPU-endian state words and this routine serializes output.

## Test and Build Signals

Successful builds should export both generic block functions. Behavioral signals include ChaCha and XChaCha users matching RFC-style test vectors, especially block-counter progression and HChaCha output word selection.
