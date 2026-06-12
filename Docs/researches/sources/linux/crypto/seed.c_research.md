# Research: sources/linux/crypto/seed.c

## Purpose
Implements the SEED block cipher as a classic `crypto_alg` cipher provider. The file includes the full key schedule, S-box tables, and encrypt/decrypt round logic described by RFC 4269.

## Important APIs/data structures
`struct seed_ctx` stores the 32-word round-key schedule. Static tables `SS0` through `SS3` and `KC` encode the SEED substitution and key-constant data. The main routines are `seed_set_key()`, `seed_encrypt()`, `seed_decrypt()`, and the `seed_alg` registration descriptor.

## Control flow
Key setup reads the 128-bit user key, iteratively derives 32 round subkeys using the SEED schedule constants and table lookups, and stores them in the context. Encryption and decryption then load 16-byte input blocks, apply the Feistel-style SEED round function with the scheduled subkeys in forward or reverse order, and write the transformed 16-byte block to the destination buffer. Module init and exit register and unregister the cipher.

## Dependencies
Depends on the generic cipher registration API, unaligned access helpers, and built-in integer types. All algorithm-specific math is local to this file; there are no child transforms or shared library backends.

## Integration points
Registers a raw block cipher named `seed`, allowing mode wrappers such as CBC-like templates to consume it as a child block primitive. It therefore participates in the same composition model as other block ciphers in the crypto directory even though the core algorithm is self-contained here.

## Risks
Large static lookup tables make maintenance noisy and make accidental corruption difficult to spot by inspection. Correctness depends on the round schedule and encrypt/decrypt symmetry, so any error in key expansion or reversed-key ordering would break interoperability immediately. Performance is also table-driven, which can matter for some microarchitectures.

## Test/build signals
Build signals are successful registration and table compilation. Runtime validation should use known SEED test vectors from RFC 4269, checking both key schedule correctness and encrypt/decrypt round-trip behavior on representative blocks.
