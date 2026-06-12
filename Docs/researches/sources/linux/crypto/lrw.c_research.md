# Research: sources/linux/crypto/lrw.c

## Purpose
Implements the LRW block-cipher mode as a skcipher template layered on top of an ECB-capable child cipher. It generates GF(2^128)-based tweak masks from a secondary key and IV-derived counter, XORs those tweaks before and after each child cipher operation, and exposes the result as an LRW transform.

## Important APIs/data structures
`struct lrw_tfm_ctx` owns the child skcipher, a precomputed `gf128mul_64k` table for the tweak key, and a `mulinc[128]` table for fast incrementing-counter updates. `struct lrw_request_ctx` stores the current tweak `t` and an embedded child `skcipher_request`. Core routines are `lrw_setkey()`, `lrw_next_index()`, `lrw_xor_tweak()`, `lrw_encrypt()`, `lrw_decrypt()`, and `lrw_create()`.

## Control flow
During key setup, the file splits the final 16 bytes from the user key as LRW key2, programs the child cipher with the remaining bytes, then builds multiplication tables for random and sequential tweak updates. On each request, `lrw_init_crypt()` seeds the initial tweak from the IV and key2. `lrw_xor_tweak_pre()` walks the request data and XORs each block with the current tweak, the child ECB transform runs over the modified buffer, and `lrw_xor_tweak_post()` replays the tweak progression to remove the mask and advance the IV-derived counter for the final block.

## Dependencies
Uses the internal skcipher template API, scatterwalk-backed skcipher walking, and the `b128ops`/`gf128mul` helpers for field multiplication. It is also soft-dependent on `ecb`, because the wrapped child cipher is expected to operate as a raw block primitive with the LRW code supplying the tweak layer.

## Integration points
The file registers the `lrw` template so users can instantiate `lrw(<block-cipher>)` transforms. It consumes a child cipher from the Crypto API, exposes standard skcipher request semantics to callers, and relies on generic skcipher walkers so it can operate across scatterlists without custom buffer management.

## Risks
Tweak generation is sensitive to endianness, counter rollover, and block alignment. The implementation assumes 16-byte block ciphers and derives the second key from the tail of the supplied key material, so mismatched key sizing or child blocksize selection is fatal. Because the tweak progression is computed twice to avoid temporary buffers, any divergence between the pre and post passes would corrupt data or IV state.

## Test/build signals
Successful template registration and the documented dependence on existing LRW vectors in `tcrypt` are the main signals. Runtime confidence comes from being able to set composite keys, process full-block requests, and reproduce known LRW test vectors without post-decrypt mismatches.
