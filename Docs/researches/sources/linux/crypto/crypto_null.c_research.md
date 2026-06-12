# Research: sources/linux/crypto/crypto_null.c

## Purpose
Registers null cryptographic primitives for testing, debugging, and protocols such as IPsec that need explicit “do nothing” cipher or digest algorithms.

## Important APIs/Data Structures
- Hash hooks `null_init()`, `null_update()`, `null_final()`, `null_digest()`, `null_hash_setkey()`.
- Cipher hooks `null_crypt()`, `null_setkey()`.
- Skcipher hook `null_skcipher_crypt()` and `null_skcipher_setkey()`.
- Registered algorithms: `digest_null`, `cipher_null`, and `ecb(cipher_null)`.

## Control Flow
All operations are intentionally trivial. Digest operations return success without mutating output state. The single-block cipher copies one null block from source to destination. The skcipher implementation copies the entire scatterlist payload only when source and destination differ; in-place operation is already a no-op.

Module init registers the cipher algorithm first, then the shash, then the skcipher, unwinding in reverse order if any step fails. Module exit unregisters all three.

## Dependencies
- Crypto API shash, cipher, and skcipher registration.
- Scatterlist copy helper `memcpy_sglist()`.

## Integration Points
- Algorithm names `digest_null` and `cipher_null` are used by consumers that want explicit no-op transforms.
- The skcipher name `ecb(cipher_null)` lets mode-based users treat the null cipher like a block primitive.

## Risks
- These algorithms provide no security; accidental production use would silently remove confidentiality or integrity.
- The digest implementation does not write output bytes, so callers must rely on the defined null digest size semantics rather than expecting zero-filled buffers from this file alone.

## Test/Build Signals
- Module aliases for `digest_null` and `cipher_null`.
- Registration ordering and unwind logic are the main local robustness signals; no dedicated tests are included.
