# Research: sources/linux/crypto/xctr.c

## Purpose
This file implements the XCTR block-cipher mode template used by HCTR2. It adapts a 16-byte block cipher into a stream-like skcipher mode where the keystream input is `IV xor counter` rather than `IV + counter`.

## Important APIs/data structures
- `crypto_xctr_crypt()`: common encrypt/decrypt entry point.
- Helpers `crypto_xctr_crypt_segment()`, `crypto_xctr_crypt_inplace()`, and `crypto_xctr_crypt_final()`.
- `crypto_xctr_create()`: template instantiation function.
- `static struct crypto_template crypto_xctr_tmpl`.
- `struct skcipher_walk`: used for segmented scatterlist traversal.

## Control flow
Template creation uses `skcipher_alloc_instance_simple()` and rejects child ciphers whose block size is not 16 bytes. The resulting mode advertises byte granularity (`cra_blocksize = 1`) but sets `chunksize` to the underlying 16-byte block to force the walk layer to present only a trailing partial block at the end. `crypto_xctr_crypt()` walks the request, choosing an in-place fast path when source and destination buffers alias and a separate-buffer path otherwise. Each full block XORs the IV with a little-endian 32-bit block counter, encrypts that tweaked IV to produce the keystream, XORs with payload, then restores the IV. The final partial-block handler performs the same keystream generation once and copies only the remaining bytes.

## Dependencies
- Crypto template and simple-cipher helpers from `<crypto/internal/cipher.h>` and `<crypto/internal/skcipher.h>`.
- Scatterlist walking via `skcipher_walk`.
- Endian helpers for the 32-bit little-endian counter.

## Integration points
- Registered as the `"xctr"` Crypto API template.
- Wraps a simple block cipher returned by `skcipher_cipher_simple(tfm)`.
- Intended for use by higher-level authenticated or length-preserving constructions such as HCTR2.

## Risks
- The implementation is explicitly limited to 16-byte block ciphers.
- Counter state is only 32 bits wide inside the IV XOR operation, so practical request length assumptions are embedded in the design.
- Correctness depends on always undoing the temporary IV XOR after each block; any future refactor that misses that symmetry would corrupt subsequent blocks.

## Test/build signals
- Creation fails with `-EINVAL` if the wrapped cipher does not have a 16-byte block size.
- Uses symmetric encrypt/decrypt callbacks, which is expected for counter-like modes.
- Module imports Crypto internal namespace and otherwise relies on standard skcipher registration.
