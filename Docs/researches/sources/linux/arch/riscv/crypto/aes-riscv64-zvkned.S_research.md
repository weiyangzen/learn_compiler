# Research: sources/linux/arch/riscv/crypto/aes-riscv64-zvkned.S

## Purpose
This assembly file implements the core AES block modes that require only the vector AES extension: ECB, CBC, and CBC-CTS.

## Important APIs/data structures
It exports `aes_ecb_encrypt_zvkned`, `aes_ecb_decrypt_zvkned`, `aes_cbc_encrypt_zvkned`, `aes_cbc_decrypt_zvkned`, and `aes_cbc_cts_crypt_zvkned`. The file defines mode-specific macros for ECB loops, CBC encrypt/decrypt, and the more complex CTS encrypt/decrypt tail handling.

## Control flow
Each public entry point starts with `aes_begin` to load round keys and branch by key size. ECB loops over whole blocks in wide vector groups. CBC encrypt chains through the IV/ciphertext one block at a time, while CBC decrypt uses vector sliding to align previous ciphertext blocks. CTS paths special-case one-block and tail cases, preserving enough state to implement ciphertext stealing without redoing all decrypt work.

## Dependencies
It depends on RV64 vector AES support (`Zvkned`) and the shared macro definitions from `aes-macros.S`.

## Integration points
The companion C glue exposes these routines through Linux skcipher algorithms for `ecb(aes)`, `cbc(aes)`, and `cts(cbc(aes))`.

## Risks
CBC-CTS is the highest-risk portion because it mixes vectorized bulk decryption with post-fixup of the final blocks. Any mistake there corrupts only edge cases, which makes regressions easy to miss without explicit CTS coverage.

## Test/build signals
Signals are passing AES ECB/CBC/CTS self-tests for all key sizes and correct behavior on short and non-block-aligned CTS requests.
