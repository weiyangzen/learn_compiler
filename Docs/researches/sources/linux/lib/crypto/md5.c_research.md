# Research: sources/linux/lib/crypto/md5.c

## Purpose

`md5.c` implements MD5 hashing and HMAC-MD5 library helpers, with optional architecture acceleration for block compression.

## Important APIs and Data Structures

- `struct md5_ctx` tracks block state, byte count, buffered data, and buffer length.
- `struct md5_block_state` holds the four MD5 chaining words.
- `struct hmac_md5_key` stores precomputed inner and outer block states.
- Exported APIs include `md5_init()`, `md5_update()`, `md5_final()`, one-shot `md5()`, HMAC key preparation, HMAC init/final, and one-shot HMAC helpers.
- `md5_block_generic()` implements the 64-step MD5 compression function.

## Control Flow

Hashing initializes the standard IV, absorbs data into 64-byte blocks, calls `md5_blocks()` for full blocks, pads with `0x80`, appends the little-endian bit length, compresses final padding blocks, emits the digest, and clears the context. HMAC preparation either hashes long raw keys or pads short keys, XORs with ipad/opad, and precomputes MD5 states after those blocks. HMAC finalization completes the inner hash, initializes from the outer precomputed state, hashes the inner digest, and emits the final MAC.

## Dependencies

The file depends on `<crypto/md5.h>`, endian helpers, string/memory clearing helpers, module/export infrastructure, and optional architecture block code through `md5_blocks_arch` when available.

## Integration Points

The exported GPL symbols serve legacy users that need MD5 or HMAC-MD5 without instantiating a crypto API transform. KUnit test vectors under `sources/linux/lib/crypto/tests/md5_kunit.c` exercise the public surface.

## Risks

MD5 is cryptographically broken for collision resistance and should only be used for legacy or non-collision-sensitive compatibility paths. Padding and length accounting must handle updates split at arbitrary byte boundaries. HMAC precomputation stores sensitive key-derived states and relies on explicit clearing of transient buffers.

## Test and Build Signals

Runtime signals include MD5 and HMAC-MD5 known-answer tests, split-update tests, empty-message tests, and long-key HMAC tests. Build signals include success with generic-only and arch-accelerated block configurations.
