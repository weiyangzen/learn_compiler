# Research: sources/linux/crypto/aegis.h

## Purpose
This header provides shared constants, block representation, and helper primitives for the AEGIS-128 implementation. It centralizes the common state contract used by the generic core and the optional SIMD backend.

## Important APIs / Data Structures
- `AEGIS_BLOCK_SIZE` defines the fundamental 16-byte block width.
- `union aegis_block` provides 64-bit, 32-bit, and byte views of a block.
- `struct aegis_state` is forward-declared so generic and SIMD code can share the same logical state without exposing the concrete layout here.
- `aegis128_have_aes_insn` is an external capability flag used by the NEON backend.
- SIMD-facing hooks:
  - `crypto_aegis128_have_simd()`
  - `crypto_aegis128_update_simd()`
  - `crypto_aegis128_init_simd()`
  - `crypto_aegis128_encrypt_chunk_simd()`
  - `crypto_aegis128_decrypt_chunk_simd()`
  - `crypto_aegis128_final_simd()`
- Inline helpers:
  - `crypto_aegis_block_xor()`
  - `crypto_aegis_block_and()`
  - `crypto_aegis_aesenc()`

## Control Flow
- The header’s core logic is in the inline helpers. `crypto_aegis_block_xor()` and `crypto_aegis_block_and()` operate on the block union in place.
- `crypto_aegis_aesenc()` implements the AES round transform used by generic AEGIS state updates, consuming AES lookup tables from the generic AES implementation.
- Runtime code in `aegis128-core.c` selects between these generic helpers and the SIMD function declarations exposed here.

## Dependencies
- Depends on `<crypto/aes.h>` for `aes_enc_tab`.
- Uses kernel alignment and type helpers from `<linux/bitops.h>` and `<linux/types.h>`.
- Shared by `aegis128-core.c` and `aegis128-neon.c`.

## Integration Points
- The generic AEGIS implementation uses `crypto_aegis_aesenc()` as its software fallback.
- The SIMD wrapper file publishes implementations for the function declarations here.
- Alignment macros such as `AEGIS_ALIGNED()` are used to decide whether fast aligned block operations can be used.

## Risks
- The generic AES-round helper depends on the AES lookup table representation; changes in the AES support layer would directly affect AEGIS.
- Alignment-sensitive code paths rely on callers honoring the block layout and alignment assumptions encoded here.
- Because both generic and SIMD backends share this header, semantic drift in state expectations would be difficult to diagnose.

## Test / Build Signals
- The presence of both generic inline operations and SIMD hook declarations signals a dual-backend design.
- Inclusion of `<crypto/aes.h>` is a build-time signal that AEGIS’s software path is coupled to generic AES support even when using an AEAD interface.
