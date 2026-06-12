# Research: sources/linux/crypto/asymmetric_keys/pkcs7_verify.c

## Purpose
Verifies the cryptographic integrity and internal certificate relationships of a parsed PKCS#7 message. It digests content, checks authenticated attributes, verifies signer signatures, and builds/validates internal X.509 chains.

## Important APIs/data structures
- `pkcs7_digest()`: computes or materializes the message bytes that the signature should verify.
- `pkcs7_get_digest()`: helper for single-signature callers that want the computed digest.
- `pkcs7_find_key()`: matches a signer to an embedded X.509 certificate.
- `pkcs7_verify_sig_chain()`: validates embedded certificate signatures upward through the message's certificate list.
- `pkcs7_verify_one()` and exported `pkcs7_verify()`.
- `pkcs7_supply_detached_data()`: supplies external content for detached signatures.

## Control flow
- `pkcs7_verify()` first enforces policy based on `usage`, especially differences between module, firmware, PE/kexec, and unspecified signatures.
- For each signer, `pkcs7_verify_one()` calls `pkcs7_digest()`, which hashes content, checks `messageDigest` authattrs when present, and re-digests or rewrites authattrs as required by the signing algorithm.
- It then finds the signer certificate, checks signing-time validity against the certificate window, and verifies the signer signature using `public_key_verify_signature()`.
- `pkcs7_verify_sig_chain()` walks up the embedded certificate chain, verifies each child cert against its issuer cert, handles loops and blacklist propagation, and tolerates unsupported crypto by pruning rather than hard-failing that path.
- Aggregate return logic prefers a successful chain, but distinguishes blacklist, bad message, rejected key, and unsupported-crypto outcomes.

## Dependencies
- Crypto shash layer for content hashing.
- Public-key verification support from `public_key.c`.
- PKCS#7 parser structures from `pkcs7_parser.h`.
- X.509 signature metadata already prepared by the certificate parser.

## Integration points
- Sits between parsing and trust validation: callers typically `pkcs7_parse_message()`, optionally `pkcs7_supply_detached_data()`, then `pkcs7_verify()`, then `pkcs7_validate_trust()`.
- PE verification and FIPS selftests both rely on this verification stage.

## Risks
- Usage policy is security-critical; for example module signatures reject authattrs unless the ML-DSA waiver is enabled.
- The file mixes digest normalization, algorithm-specific behavior, and chain construction, so unsupported algorithms must be surfaced consistently as `-ENOPKG`.
- Certificate-chain loop handling and blacklist propagation are easy places for subtle trust bugs.

## Test/build signals
- Build signal: linked into `pkcs7_message.o`.
- Runtime signal: exports `pkcs7_verify` and `pkcs7_supply_detached_data`.
- Indirect test signal: consumed by `selftest.c` and by PE/PKCS#7 verification entry points.
