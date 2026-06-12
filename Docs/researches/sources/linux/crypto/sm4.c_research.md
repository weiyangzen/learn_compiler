# Research: sources/linux/crypto/sm4.c

## Purpose
`sm4.c` is the generic SM4 library implementation used by other SM4-based crypto drivers. It exposes the SM4 round constants, key expansion routine, and single-block encrypt/decrypt primitive, but it does not itself register a crypto algorithm type.

## Important APIs And Data Structures
- Constant tables exported to other code: `crypto_sm4_fk`, `crypto_sm4_ck`, `crypto_sm4_sbox`.
- Internal transforms: `sm4_t_non_lin_sub()`, `sm4_key_lin_sub()`, `sm4_enc_lin_sub()`, `sm4_key_sub()`, `sm4_enc_sub()`, `sm4_round()`.
- Public library entry points: `sm4_expandkey(struct sm4_ctx *ctx, const u8 *in_key, unsigned int key_len)` and `sm4_crypt_block(const u32 *rk, u8 *out, const u8 *in)`.
- `struct sm4_ctx`: defined in `<crypto/sm4.h>`, containing encryption and decryption round-key arrays.

## Control Flow
`sm4_expandkey()` validates the supplied key length against `SM4_KEY_SIZE`, loads the 128-bit key as four big-endian words, mixes in the fixed `fk` constants, then iterates 32 rounds of key schedule generation in groups of four. Each round updates the working words with `sm4_key_sub()` and writes both forward round keys (`rkey_enc`) and reversed decrypt round keys (`rkey_dec`) into the caller’s context.

`sm4_crypt_block()` performs single-block encryption or decryption depending on which round-key array the caller passes. It loads four big-endian state words, applies 32 rounds of `sm4_round()` in groups of four, and stores the output in reversed word order as required by the SM4 specification.

## Dependencies
- `<crypto/sm4.h>` for `struct sm4_ctx`, constants such as `SM4_KEY_SIZE`, and consumers of the library interface.
- Unaligned big-endian load/store helpers from `linux/unaligned.h`.
- Module infrastructure only for symbol export and metadata.

## Integration Points
- `sm4_generic.c` uses `sm4_expandkey()` and `sm4_crypt_block()` to register the actual `crypto_alg` cipher implementation.
- Hardware-accelerated or mode-specific SM4 implementations can reuse the exported constants and key schedule/block routines.
- Because this file is a library, callers decide whether to use `rkey_enc` or `rkey_dec`.

## Risks
- The implementation assumes the caller passes a non-NULL `struct sm4_ctx` and valid buffers; only key length is checked explicitly.
- Endianness is handled explicitly with big-endian loads/stores. Consumers that try to reinterpret state directly instead of using the helpers can easily break interoperability.
- Key schedule and round tables are performance-critical shared state; any accidental change affects all users built on this library.

## Test/Build Signals
- Build signals: exported symbols `sm4_expandkey` and `sm4_crypt_block` are the main linkage contract.
- Runtime coverage should include known-answer tests for key expansion, encrypt/decrypt round-trip, and interoperability between this library and `sm4_generic.c`.
- A bad key length should return `-EINVAL`; that is the primary explicit failure path in this file.
