# Research: sources/linux/crypto/lskcipher.c

## Purpose
Defines the `lskcipher` linear symmetric-key cipher type and its common helper layer. It standardizes key validation, alignment handling, direct-buffer encrypt/decrypt entry points, scatterlist walking, registration helpers, and a simple instance-construction path for algorithms that want to present a linear streaming cipher interface.

## Important APIs/data structures
The central types are `struct crypto_lskcipher`, `struct lskcipher_alg`, `struct lskcipher_instance`, and `struct crypto_lskcipher_spawn` from the local `skcipher.h`. Exported helpers include `crypto_lskcipher_setkey()`, `crypto_lskcipher_encrypt()`, `crypto_lskcipher_decrypt()`, `crypto_lskcipher_encrypt_sg()`, `crypto_lskcipher_decrypt_sg()`, `crypto_grab_lskcipher()`, `crypto_alloc_lskcipher()`, `crypto_register_lskcipher()`, and `lskcipher_alloc_instance_simple()`.

## Control flow
Callers either use the direct linear buffer API or route skcipher requests through the SG adapter. Setkey first enforces min/max keysize and falls back to an aligned bounce buffer when needed. Direct encryption/decryption similarly bounce through page-sized temporary buffers if any pointer violates the transform alignmask. For scatterlist requests, `crypto_lskcipher_crypt_sg()` copies the IV into request context, derives continuation/final flags from the request flags, walks the source and destination segments, and repeatedly calls the algorithm-provided `encrypt` or `decrypt` callback.

## Dependencies
Depends on the generic Crypto API object model, netlink reporting types, `seq_file` reporting, and the local `skcipher.h` definitions that bridge lskcipher with the broader skcipher infrastructure. Algorithms using this layer must provide concrete init, exit, setkey, encrypt, and decrypt callbacks that obey the lskcipher alignment and chunking contract.

## Integration points
This file is infrastructure, not an algorithm. Other crypto modules register `lskcipher_alg` descriptors through these helpers, and standard Crypto API consumers allocate and drive them through the exported functions. The SG bridge also lets lskcipher implementations plug into existing skcipher-based callers without duplicating walk logic.

## Risks
The unaligned slow paths rely on temporary buffers and state-size aware IV copying, so any algorithm that misreports blocksize, chunksize, ivsize, or statesize can corrupt streaming state. The SG wrapper interprets `CRYPTO_SKCIPHER_REQ_CONT` and `CRYPTO_SKCIPHER_REQ_NOTFINAL`, so mismatched flag usage by callers or algorithms can break message framing. As infrastructure, bugs here would affect every lskcipher implementation rather than a single algorithm.

## Test/build signals
Build confidence comes from successful export of the lskcipher type, netlink report hooks, and simple-instance helpers. Runtime signals include correct handling of aligned and unaligned buffers, successful SG streaming with continuation flags, and clean registration/unregistration of single or batched lskcipher algorithms.
