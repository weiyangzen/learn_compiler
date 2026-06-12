# Research: sources/linux/crypto/hmac.c

## Purpose
- Implements HMAC as both shash and ahash crypto templates, deriving keyed hash wrappers from an underlying unkeyed digest algorithm.
- The file is the generic composition layer that precomputes inner and outer pads, delegates all message processing to a child hash, and exposes resulting transforms under `hmac(...)` names.

## Important APIs/Data Structures
- Key structures are `struct hmac_ctx` and `struct ahash_hmac_ctx`, each holding a child hash transform and two exported/imported state buffers containing the precomputed ipad/opad states.
- Important functions include `hmac_setkey()` / `hmac_setkey_ahash()`, the init/update/finup/export/import callback families for shash and ahash, the template constructors `hmac_create()` / `hmac_create_shash()`, and the registered templates `hmac` and `hmac-shash`.

## Control Flow
- Setkey logic optionally hashes oversized keys down to the digest size, zero-pads them to the hash block size, XORs the bytes into ipad/opad constants, then precomputes and stores the child hash state after hashing each pad once.
- Each digest operation imports the stored ipad state into the child hash, processes user data, finalizes to a temporary digest, imports the stored opad state, and hashes that intermediate digest again to produce the final HMAC output; ahash paths additionally bridge async callbacks and child request embedding.

## Dependencies
- Depends on internal hash template APIs, stack request helpers, and child shash/ahash spawn mechanisms.
- FIPS policy feeds directly into `hmac_setkey()` and `hmac_setkey_ahash()`, which reject keys shorter than 112 bits when `fips_enabled` is true.

## Integration Points
- Integrates as two template frontends so callers can request `hmac(sha256)` or explicitly `hmac-shash(sha256)` and receive an inherited algorithm with raised priority and propagated export/import semantics.
- The ahash constructor marks the resulting algorithm with `CRYPTO_ALG_REQ_VIRT` and increases priority relative to the child, making it fit into the normal async hash selection and request-routing logic.

## Risks
- State export/import is central to performance and correctness; if the stored ipad/opad states diverge from the child hash's real internal format, every HMAC operation will fail in a non-obvious way.
- The FIPS key-length check is policy-sensitive and could surprise callers migrating existing short-key HMAC uses into FIPS mode, where the same algorithm registration succeeds but `setkey` starts returning `-EINVAL`.

## Test/Build Signals
- Build signals are successful registration of `hmac` and `hmac-shash` templates and proper linkage against the shash/ahash internal APIs.
- Runtime confidence comes from crypto selftests instantiating HMAC over common digests and verifying async and sync export/import behavior; the file itself contains no embedded test vectors.
