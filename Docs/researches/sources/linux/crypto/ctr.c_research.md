# Research: sources/linux/crypto/ctr.c

## Purpose
`ctr.c` implements the generic CTR block-cipher mode template plus the RFC 3686 variant that derives a full counter block from `nonce || IV || counter`. It turns block ciphers into stream-like skcipher instances.

## Important APIs and Data Structures
`crypto_ctr_crypt()` is the core encrypt/decrypt routine for plain CTR. Since CTR is symmetric, the same function is used for both directions.

`struct crypto_rfc3686_ctx` stores the spawned child skcipher and the per-key RFC 3686 nonce. `struct crypto_rfc3686_req_ctx` stores the synthesized IV/counter block and a nested subrequest.

Template constructors are `crypto_ctr_create()` for `ctr(...)` and `crypto_rfc3686_create()` for `rfc3686(...)`.

## Control Flow
Plain CTR mode starts in `crypto_ctr_crypt()`, which initializes a `skcipher_walk`, processes full blocks either in-place (`crypto_ctr_crypt_inplace()`) or copy-style (`crypto_ctr_crypt_segment()`), then handles the tail with `crypto_ctr_crypt_final()`. All variants encrypt the counter block, XOR it with plaintext/ciphertext, and increment the counter with `crypto_inc()`.

`crypto_ctr_create()` allocates a simple skcipher instance around an underlying block cipher. It rejects ciphers with block sizes under 4 bytes or not divisible by 4, forces the exposed blocksize to 1 because CTR is stream-like, and sets `chunksize` so partial blocks appear only at the end of the walk.

RFC 3686 uses a spawned child skcipher. `crypto_rfc3686_setkey()` splits the nonce from the tail of the supplied key and forwards the remainder to the child cipher. `crypto_rfc3686_crypt()` assembles the counter block, initializes the counter field to 1, forwards the request to the child, and always invokes child encryption because CTR decrypt is also encryption of the counter stream.

## Dependencies
The file depends on the skcipher template helpers, classic `crypto_cipher` helpers, `crypto_inc()` from `crypto/ctr.h`, and generic crypto template registration machinery from `algapi` and `internal/skcipher`.

RFC 3686 depends on nested request sizing and spawned child skciphers.

## Integration Points
Consumers instantiate `ctr(<block-cipher>)` or `rfc3686(<block-cipher>)`. The resulting algorithms inherit priority, alignment, and key-size constraints from the underlying cipher.

The RFC 3686 template is commonly used by IPsec and protocol code that expects a nonce-packed key format and a 32-bit initial counter.

## Risks
The implementation assumes the underlying block size is suitable for `crypto_inc()`. That is why creation rejects sizes that are not multiples of 4.

Correctness depends on request IV semantics. For RFC 3686, callers supply only the per-message IV portion; the module injects the stored nonce and fixed starting counter.

CTR mode reuses the block cipher’s encrypt primitive only. Any future child algorithm that does not expose a normal block encrypt path would be incompatible.

## Test/Build Signals
The file registers templates in `crypto_ctr_module_init()` and unregisters them in `crypto_ctr_module_exit()`. Module aliases advertise both `ctr` and `rfc3686`.

Successful instance creation is gated by type checking, child spawn success, and block-size validation, so build/runtime signal quality is mostly in whether templates instantiate and process aligned plus tail-length requests correctly.
