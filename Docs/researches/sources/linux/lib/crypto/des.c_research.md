# Research: sources/linux/lib/crypto/des.c

## Purpose

`des.c` implements DES and Triple-DES EDE block cipher primitives for the kernel crypto library, including key expansion, weak-key handling, encryption, and decryption.

## Important APIs and Data Structures

- `struct des_ctx` stores the expanded DES key schedule.
- `struct des3_ede_ctx` stores three DES key schedules for EDE mode.
- Lookup tables `pc1`, `rs`, `pc2`, and `S1`..`S8` implement DES permutations and S-boxes.
- Macros `IP`, `FP`, and `ROUND` implement initial/final permutations and Feistel rounds.
- Exported APIs are `des_expand_key()`, `des_encrypt()`, `des_decrypt()`, `des3_ede_expand_key()`, `des3_ede_encrypt()`, and `des3_ede_decrypt()`.

## Control Flow

Key expansion transforms the raw key through PC-1/PC-2 tables and rotation schedule into round subkeys, returning an error for invalid key length or weak keys according to internal policy. DES encryption loads an 8-byte block, applies the initial permutation, runs 16 Feistel rounds with the expanded schedule, applies the final permutation, and stores the block. Decryption uses the same round logic with reversed subkey order. Triple-DES expands three keys and applies encrypt-decrypt-encrypt for encryption and decrypt-encrypt-decrypt for decryption.

## Dependencies

The file depends on `<crypto/des.h>` and `<crypto/internal/des.h>` for contexts and key-size constants, bit rotation helpers, unaligned accesses, Linux crypto error codes, FIPS state, export/module infrastructure, and fixed-width kernel types.

## Integration Points

The exported primitives back generic DES/3DES users in the kernel crypto stack. FIPS handling and weak-key detection affect whether callers can accept a key. Higher-level cipher modes supply block iteration; this file only transforms one block at a time.

## Risks

DES and 3DES are legacy algorithms with limited security margin; their presence is primarily compatibility-driven. Table lookups can be data-dependent and are not ideal for side-channel-sensitive contexts. Key schedule correctness depends on large static tables and bit-order conventions. FIPS policy changes may alter acceptance of weak or deprecated keys.

## Test and Build Signals

Build signals are exported DES/3DES symbols resolving for crypto users. Runtime signals should include known-answer tests for key expansion, single-block encryption/decryption, reversed decryption schedules, weak-key rejection, and FIPS-mode behavior where applicable.
