# Research: sources/linux/lib/crypto/arm64/aes-modes.S

## Purpose

This shared assembly template implements arm64 AES block cipher modes. It is included by both the CE and NEON frontends to generate backend-prefixed mode functions.

## Important APIs/Data Structures

Generated entry points include `aes_ecb_encrypt`, `aes_ecb_decrypt`, `aes_cbc_encrypt`, `aes_cbc_decrypt`, `aes_cbc_cts_encrypt`, `aes_cbc_cts_decrypt`, `aes_ctr_encrypt`, `aes_xctr_encrypt`, `aes_xts_encrypt`, `aes_xts_decrypt`, `aes_essiv_cbc_encrypt`, `aes_essiv_cbc_decrypt`, and `aes_mac_update`, with prefixes supplied by the including file. Local helpers process 4x or 5x block strides depending on `MAX_STRIDE`.

## Control Flow

The template defines local multi-block encrypt/decrypt helpers, then emits each mode’s public function. ECB streams independent blocks. CBC handles feedback chaining. CBC-CTS and XTS include tail/ciphertext-stealing paths using a permutation table. CTR and XCTR generate counter blocks and xor keystream. ESSIV-CBC encrypts the IV before normal CBC processing. MAC update repeatedly encrypts a chaining value.

## Dependencies

It depends on macros supplied by `aes-ce.S` or `aes-neon.S`: `AES_FUNC_START`, `AES_FUNC_END`, AES block primitives, XTS mask helpers, and `MAX_STRIDE`.

## Integration Points

The generated `ce_aes_*` and `neon_aes_*` symbols are exported from `aes.h` for use by internal crypto mode implementations.

## Risks

This is high-blast-radius template code. A change can affect two backend families and many modes. Tail handling, counter byte order, tweak multiplication, and overlapping input/output behaviour are key risks.

## Test and Build Signals

Signals include both CE and NEON assembly instances building, mode known-answer tests for all generated modes, CTS and partial-tail coverage, XTS sector tests, and in-place encryption/decryption tests.
