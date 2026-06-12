# Research: sources/linux/crypto/cts.c

## Purpose
`cts.c` implements CBC Ciphertext Stealing as described by RFC 2040/RFC 3962. It provides a skcipher template that can encrypt/decrypt inputs whose length is at least one block but not necessarily a multiple of the block size.

## Important APIs and Data Structures
`struct crypto_cts_ctx` holds the spawned child skcipher. `struct crypto_cts_reqctx` stores temporary scatterlists, the offset of the final partial block, and a nested subrequest.

Primary entry points are `crypto_cts_encrypt()` and `crypto_cts_decrypt()`, with helper continuations `crypto_cts_encrypt_done()` and `crypto_cts_decrypt_done()`.

The two CBC-stealing transforms are isolated in `cts_cbc_encrypt()` and `cts_cbc_decrypt()`.

## Control Flow
For exactly one block, encrypt/decrypt is delegated directly to the child cipher. For longer inputs, `crypto_cts_encrypt()` first encrypts all but the final possibly short block via the child cipher, then `cts_cbc_encrypt()` steals ciphertext bytes from the previous block, repacks the last two blocks in a stack buffer, writes them back through scatterwalk helpers, and re-encrypts the penultimate block.

Decryption mirrors that process. `crypto_cts_decrypt()` decrypts up to the penultimate block, captures the IV needed for the last phase, then `cts_cbc_decrypt()` reconstructs the padded last block, derives the final plaintext fragment, rebuilds the synthetic prior ciphertext block, and decrypts it.

Template creation in `crypto_cts_create()` allocates a child CBC-like skcipher instance, sizes the request context to hold nested request state plus aligned scratch space, and registers the wrapper as `cts(...)`.

## Dependencies
The file depends heavily on `scatterwalk_map_and_copy()`, `scatterwalk_ffwd()`, nested `skcipher_request` forwarding, and the skcipher template APIs.

It assumes the child algorithm is block based and that CBC semantics make sense for the stealing transform.

## Integration Points
This template is instantiated over an underlying skcipher, typically CBC mode over a block cipher. Callers use it when protocol framing requires exact-length encryption without padding expansion.

The implementation is async-friendly: child completion either immediately continues to the steal/fixup phase or completes later through the request callback chain.

## Risks
The code is sensitive to off-by-one and offset math around the final two blocks. The request must be at least one block; shorter inputs are rejected with `-EINVAL`.

Temporary plaintext/ciphertext fragments live on the stack in `d[]`; the code scrubs them with `memzero_explicit()`, and changes should preserve that behavior.

Because the code rewrites portions of destination scatterlists in-place, mistakes in `offset` or SG forwarding would corrupt neighboring data rather than fail cleanly.

## Test/Build Signals
The module registers a `cts` crypto template and exposes `MODULE_ALIAS_CRYPTO("cts")`.

Useful runtime signals are successful instantiation over a block skcipher, correct behavior for exact-block and non-block-multiple lengths, and correct async completion through the child request callbacks.
