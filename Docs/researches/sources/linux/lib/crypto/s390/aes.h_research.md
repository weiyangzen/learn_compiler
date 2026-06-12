# Research: sources/linux/lib/crypto/s390/aes.h

## Purpose

`aes.h` provides the s390 AES architecture hook using CP Assist for Cryptographic Functions (CPACF). It uses hardware AES for supported key sizes and falls back to generic AES otherwise.

## Important APIs and Data Structures

- Static keys: `have_cpacf_aes128`, `have_cpacf_aes192`, and `have_cpacf_aes256`.
- Hook functions: `aes_preparekey_arch()`, `aes_encrypt_arch()`, `aes_decrypt_arch()`, and `aes_mod_init_arch()`.
- Helper `aes_crypt_s390()` dispatches one block to `cpacf_km()`.
- Accelerated key storage uses `raw_key`; fallback uses expanded round keys and inverse round keys.

## Control Flow

Key preparation checks the requested key length. If CPACF supports that AES variant, it copies the raw key and returns; otherwise it expands generic round keys. Encryption and decryption call `aes_crypt_s390()`, which selects the proper CPACF function code and returns true on hardware use. If hardware is unavailable for that key length, the wrapper calls the generic AES encrypt/decrypt routine. Initialization queries CPACF KM functions after confirming MSA CPU support and enables per-key-size static keys.

## Dependencies

The header depends on s390 CPACF helpers, CPU feature detection, AES generic helpers, and AES key structure layouts that include both raw-key and round-key storage.

## Integration Points

It is included by the common AES library for s390 builds. It allows different AES key sizes to be accelerated independently according to CPACF query results.

## Risks

The raw-key optimization means fallback requires generic expansion when CPACF is unavailable; key preparation must choose the correct storage form for each key size. `aes_decrypt_arch()` casts `struct aes_key` to `struct aes_enckey` for shared access to length/raw key fields, so structure layout compatibility is assumed. CPACF function codes must include `CPACF_DECRYPT` only for decrypt.

## Test and Build Signals

Build signals include successful s390 compilation with CPACF headers. Runtime signals include AES 128/192/256 known-answer tests on CPACF-capable and fallback-only configurations, per-key-size feature-query checks, and encryption/decryption equivalence with generic AES.
