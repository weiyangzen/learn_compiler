# Research: sources/linux/crypto/blowfish_generic.c

## Purpose
Registers the generic single-block Blowfish cipher implementation with the Crypto API, using the shared key schedule from `blowfish_common.c` and providing endian-correct encrypt/decrypt entry points.

## Important APIs/Data Structures
- `bf_encrypt()` / `bf_decrypt()`: block operations over 8-byte inputs.
- `struct crypto_alg alg`: registered as `blowfish` / `blowfish-generic`.
- `blowfish_setkey()`: imported common key-schedule routine.

## Control Flow
Each encrypt/decrypt call reads two big-endian 32-bit halves from the input block, performs the fully unrolled Feistel round sequence against the pre-expanded `bf_ctx`, and writes the resulting halves back in big-endian order. Decryption runs the same round macro in reverse P-array order.

Module init registers one `CRYPTO_ALG_TYPE_CIPHER` instance with an 8-byte block size, context size `sizeof(struct bf_ctx)`, and the standard Blowfish key-size range. Module exit unregisters it.

## Dependencies
- Shared `struct bf_ctx` and `blowfish_setkey()`.
- Unaligned big-endian load/store helpers.
- Crypto API cipher registration.

## Integration Points
- Public algorithm names `blowfish` and `blowfish-generic`.
- Intended as the software fallback when no architecture-specific Blowfish implementation has higher priority.

## Risks
- Only single-block cipher operations live here; modes like CBC/CTR depend on external template composition.
- Endianness handling is split between this file and the common scheduler, so cross-file changes must preserve that contract.

## Test/Build Signals
- Registration success is the primary build signal.
- Module aliases allow auto-selection by name.
- No dedicated self-tests are embedded in this source.
