# Research: sources/linux/crypto/krb5/rfc8009_aes2.c

## Purpose
- Implements the RFC8009 AES-HMAC-SHA2 Kerberos profile, including its KDF-HMAC-SHA2 derivation, PRF, and AEAD framing differences.
- It adds newer AES128/AES256 enctypes that still reuse shared Kerberos API and MIC helpers while customizing key derivation and authenticated-encryption metadata handling.

## Important APIs/Data Structures
- Important functions are `rfc8009_calc_KDF_HMAC_SHA2()`, `rfc8009_calc_PRF()`, `rfc8009_calc_Ke()`, `rfc8009_calc_Ki()`, `rfc8009_encrypt()`, `rfc8009_decrypt()`, the profile object `rfc8009_crypto_profile`, and the descriptors `krb5_aes128_cts_hmac_sha256_128` and `krb5_aes256_cts_hmac_sha384_192`.
- The file also defines the empty `rfc8009_no_context` buffer used when deriving Ke/Kc/Ki without an explicit context string.

## Control Flow
- The KDF allocates a keyed HMAC shash, assembles `0x00000001 | label | 0x00 | context | k`, computes one HMAC block, and truncates it to the requested key length; PRF and Ke/Ki/Kc are then simple wrappers that choose the right label/context/bit length.
- Encryption and decryption allocate AEAD request space plus two IV-sized scratch areas, prepend the starting IV as associated data by building a two-element SG chain, then call the authenc AEAD and adjust offsets the same way the shared RFC3961 path does after authentication succeeds.

## Dependencies
- Depends on authenc AEAD helpers, keyed HMAC shash algorithms (`hmac(sha256)` or `hmac(sha384)`), and the shared KRB5 helpers for checksum key packaging and MIC generation/verification.
- Runtime operation requires the authenc algorithm names embedded in the descriptors, such as `authenc(hmac(sha256),cts(cbc(aes)))`, to resolve successfully through the crypto API.

## Integration Points
- Integrates newer AES-SHA2 Kerberos enctypes into the same public KRB5 API dispatch table used by the rest of the subtree.
- Its custom AEAD path is an integration point with the underlying authenc algorithm because RFC8009 requires the starting IV to be included in the authenticated data, which differs from the shared RFC3961 framing.

## Risks
- The file manually composes associated-data SGs containing the starting IV; if that scratch area is not initialized exactly as expected by the underlying AEAD, authentication results will be wrong even though encryption/decryption calls succeed structurally.
- Descriptor metadata must stay synchronized with the derivation logic, especially the `Kc_len`, `Ki_len`, `cksum_len`, and `prf_len` values, or key truncation and checksum sizing will silently diverge from RFC8009.

## Test/Build Signals
- Build signals are successful linkage against authenc and HMAC-SHA2 primitives and successful inclusion in `krb5.o`.
- Runtime confidence comes from Kerberos selftests validating PRF, key derivation, and authenticated encryption for the AES-SHA2 enctypes when enabled.
