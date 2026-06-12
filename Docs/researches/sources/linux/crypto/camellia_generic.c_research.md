# Research: sources/linux/crypto/camellia_generic.c

## Purpose
Implements the generic software Camellia block cipher, including full key expansion for 128/192/256-bit keys and the block encrypt/decrypt routines registered with the Crypto API.

## Important APIs/Data Structures
- Large precomputed S-box/permutation tables `camellia_sp*`.
- Key schedule helpers `camellia_setup128()`, `camellia_setup192()`, `camellia_setup256()`, `camellia_setup_tail()`.
- Round functions/macros `CAMELLIA_F`, `CAMELLIA_FLS`, `CAMELLIA_ROUNDSM`.
- `camellia_do_encrypt()`, `camellia_do_decrypt()`.
- `struct camellia_ctx`: stores key length and expanded subkey table.

## Control Flow
`camellia_set_key()` validates key size, records it, and dispatches to the matching key expansion path. The 192-bit path pads to 256-bit form by complementing the final 64 bits, then reuses the 256-bit scheduler. The setup routines generate whitening keys, round keys, and FL/FLinv material through rotations and repeated `CAMELLIA_F` applications using the sigma constants.

Encryption/decryption read a 128-bit block as four big-endian words, choose `max = 24` or `32` round-key groups depending on key length, and run the appropriate round schedule. Both helper functions leave the left/right halves swapped, so the public wrappers perform the final output reorder when writing the ciphertext/plaintext.

## Dependencies
- Crypto API single-block cipher registration.
- Bit rotation and unaligned big-endian access helpers.

## Integration Points
- Registered as `camellia` / `camellia-generic`.
- Supplies the software implementation used by mode templates such as CBC/CTR.

## Risks
- This file is macro-heavy and stateful; small changes can silently break round ordering or whitening placement.
- Expanded key generation is complex enough that maintenance risk is higher than in wrapper-style algorithms.
- No constant-time commentary appears here; side-channel posture depends on table-lookups and platform context.

## Test/Build Signals
- Build signal is successful `crypto_register_alg()`.
- No local test harness exists; correctness depends on Crypto API self-tests and consumers.
