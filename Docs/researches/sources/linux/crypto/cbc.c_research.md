# Research: sources/linux/crypto/cbc.c

## Purpose
Implements the `cbc` lskcipher template, turning an underlying single-block local skcipher into CBC mode with explicit handling for in-place and out-of-place operation.

## Important APIs/Data Structures
- `crypto_cbc_encrypt_segment()`, `crypto_cbc_encrypt_inplace()`.
- `crypto_cbc_decrypt_segment()`, `crypto_cbc_decrypt_inplace()`.
- `crypto_cbc_create()`: template instantiation and validation.
- `struct lskcipher_instance` produced by `lskcipher_alloc_instance_simple()`.

## Control Flow
The encrypt path selects either an in-place or separate-buffer loop. For each full block, CBC encrypt XORs the plaintext with the current IV, encrypts one block through the child cipher, and updates the IV with the resulting ciphertext. The decrypt path similarly distinguishes in-place handling because it needs the previous ciphertext block while overwriting the current plaintext; the in-place version walks backward from the final full block to preserve chaining input.

Both entry points return the number of leftover bytes from partial trailing data. If the caller marks the request as final and bytes remain, the code returns `-EINVAL`, enforcing whole-block semantics at message boundaries.

`crypto_cbc_create()` rejects child algorithms whose block size is not a power of two or which expose an internal streaming state size, then registers the instance.

## Dependencies
- Crypto API `lskcipher` template helpers.
- `crypto_xor()` and block/IV sizing helpers.

## Integration Points
- Registered as template `cbc`.
- Wraps any suitable lskcipher child chosen via Crypto API template instantiation.

## Risks
- In-place decryption is easy to break because it relies on reverse traversal and temporary IV preservation.
- Partial-block handling is delegated to caller framing via `CRYPTO_LSKCIPHER_FLAG_FINAL`.

## Test/Build Signals
- No local tests; successful template registration is the module-level signal.
- Module alias `cbc` supports automatic template resolution.
