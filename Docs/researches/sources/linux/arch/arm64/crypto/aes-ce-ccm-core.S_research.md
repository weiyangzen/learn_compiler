# Research: sources/linux/arch/arm64/crypto/aes-ce-ccm-core.S

## Purpose
This assembly file implements the hot-path AES-CCM encrypt/decrypt transform for arm64 CPUs with ARMv8 Crypto Extensions. It performs combined CTR encryption/decryption and CBC-MAC updates using AES instructions directly.

## Important APIs/data structures
The exported entry points are `ce_aes_ccm_encrypt` and `ce_aes_ccm_decrypt`. Internally, macros such as `load_round_keys`, `dround`, `aes_encrypt`, and `aes_ccm_do_crypt` structure the code, while vector registers hold round keys, the running MAC, the counter block, plaintext/ciphertext blocks, and tail-permutation data.

## Control flow
The code loads expanded round keys, initializes the MAC from memory, loops over full 16-byte blocks, increments the counter in big-endian form, runs parallel AES on the MAC and counter block, applies encrypt-vs-decrypt data flow differences, handles partial tails in `ce_aes_ccm_crypt_tail`, and optionally performs the final CCM tag encryption using the saved initial counter IV.

## Dependencies
It depends on arm64 AES instructions (`aese`, `aesmc`), the calling convention expected by the C glue, little-endian handling macros such as `CPU_LE`, and pre-expanded AES round keys supplied by the generic AES code.

## Integration points
The file is called exclusively from `aes-ce-ccm-glue.c`, which handles AEAD request walking, AAD processing, IV preparation, and tag verification before delegating bulk block work here.

## Risks
The code is performance-critical and subtle: counter endianness, tail masking, and the encrypt/decrypt differences in MAC update ordering are easy places for latent bugs. Assembly/macros also make correctness review harder than in the C glue.

## Test/build signals
Signals include successful assembly with crypto-extension support, correct linkage into `aes-ce-ccm.o`, and passing AES-CCM known-answer or crypto API self-tests, especially around partial tails and authentication tags.
