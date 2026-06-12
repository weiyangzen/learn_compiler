# Research: sources/linux/lib/crypto/arc4.c

## Purpose
This file implements the ARC4 stream cipher library, including key scheduling and byte-stream encryption/decryption. ARC4 encryption and decryption are identical XOR operations against the generated keystream.

## Important APIs/data structures
The exported APIs are `arc4_setkey(struct arc4_ctx *ctx, const u8 *in_key, unsigned int key_len)` and `arc4_crypt(struct arc4_ctx *ctx, u8 *out, const u8 *in, unsigned int len)`. `struct arc4_ctx` supplies the permutation array `S[256]` and indices `x` and `y`.

## Control flow
`arc4_setkey()` initializes `S` to the identity permutation, then performs the ARC4 key-scheduling algorithm by swapping entries according to the key bytes, wrapping `k` at `key_len`. `arc4_crypt()` loads the saved indices, advances the permutation and indices for each byte, emits `in ^ S[a]`, and writes updated indices back to the context.

## Dependencies
The file depends on `<crypto/arc4.h>` for context definitions and kernel export/module headers for symbol visibility.

## Integration points
It is built as `libarc4.o` under `CONFIG_CRYPTO_LIB_ARC4`. Callers own context allocation and must call `arc4_setkey()` before `arc4_crypt()`.

## Risks
ARC4 is cryptographically obsolete for new designs; this library should only serve legacy protocols. `arc4_setkey()` assumes `key_len` is nonzero, because otherwise `in_key[k]` and the wrap logic are invalid. The context is mutable and not safe for concurrent users without external serialization.

## Test/build signals
Build requires `CONFIG_CRYPTO_LIB_ARC4`. Correctness should be validated with ARC4 known-answer vectors, zero-length crypt calls, in-place operation, and repeated calls that continue the keystream across context state.
