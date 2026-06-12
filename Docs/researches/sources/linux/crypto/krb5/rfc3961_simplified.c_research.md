# Research: sources/linux/crypto/krb5/rfc3961_simplified.c

## Purpose
- Implements the shared RFC3961 'simplified profile' mechanics used by multiple Kerberos enctypes.
- It provides the common hash, n-fold, derived-key, AEAD packaging, and MIC verification logic for CBC/CTS plus keyed-checksum Kerberos schemes.

## Important APIs/Data Structures
- Important entry points are `crypto_shash_update_sg()`, `authenc_derive_encrypt_keys()`, `authenc_load_encrypt_keys()`, `rfc3961_derive_checksum_key()`, `rfc3961_load_checksum_key()`, `krb5_aead_encrypt()`, `krb5_aead_decrypt()`, `rfc3961_get_mic()`, `rfc3961_verify_mic()`, and the exported profile object `rfc3961_simplified_profile`.
- Key internal helpers are `rfc3961_calc_H()`, `rfc3961_nfold()`, `rfc3961_calc_DK()`, `rfc3961_calc_E()`, and `rfc3961_calc_PRF()`, which collectively implement the RFC's basic building blocks.

## Control Flow
- Key derivation follows the RFC3961 chain closely: hash input when needed, `nfold` constants into cipher blocks, iteratively encrypt blocks to build the derived random stream, then optionally run `random_to_key()` before packaging Ke/Ki/Kc into either authenc AEAD keys or shash keys.
- Message processing then allocates request/hash scratch space, optionally inserts a random confounder, calls the keyed AEAD for encrypt/decrypt, or computes and verifies MIC bytes over optional metadata plus SG-backed payload ranges using shash import/export logic.

## Dependencies
- Depends on authenc AEAD packaging, sync skcipher operations for derivation encryption, shash APIs, scatterlist iteration helpers, and random bytes for confounder generation.
- It is profile-generic but still driven by per-enctype metadata such as block length, checksum length, derivation cipher name, and optional `random_to_key` callback.

## Integration Points
- Serves as the shared implementation profile used by at least the AES-SHA1 enctypes in `rfc3962_aes.c`, and parts of its helper set are reused by the Camellia and AES-SHA2 profiles for checksum key packaging and AEAD/MIC handling.
- The `authenc_*` helpers are the bridge from Kerberos key-derivation semantics into the generic kernel `authenc(...)` AEAD key format expected by underlying crypto algorithms.

## Risks
- This file handles many wire-format boundaries at once: confounder placement, padding, checksum offsets, SG iteration, and authenc key packaging. A small offset bug can break interoperability across all RFC3961-derived enctypes.
- Several helpers allocate and assemble variable-sized scratch buffers manually, so drift in alignment helpers or digest/block sizes can turn into subtle memory-layout bugs rather than obvious compile errors.

## Test/Build Signals
- Build signals include successful compilation against authenc, sync skcipher, shash, and scatterlist APIs, plus correct linkage of `rfc3961_simplified_profile` consumers.
- Runtime confidence comes primarily from Kerberos selftests validating PRF, key derivation, encryption, and MIC behavior against known vectors when that config is enabled.
