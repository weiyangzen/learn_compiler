# Research: sources/linux/crypto/asymmetric_keys/x509_public_key.c

## Purpose
Bridges parsed X.509 certificates into the asymmetric key type by preparing signature parameters, checking self-signed certificates, and registering an asymmetric-key parser that turns X.509 blobs into `public_key_subtype` payloads.

## Important APIs/data structures
- `x509_get_sig_params()`: hashes the certificate TBS, checks blacklist status, copies raw signature bytes, and prepares the digest for later verification.
- `x509_check_for_self_signed()`: compares subject vs issuer and optional AKID/SKID information, then verifies the self-signature when possible.
- `x509_key_preparse()`: converts a parsed certificate into asymmetric-key payload fields and proposed description text.
- `static struct asymmetric_key_parser x509_key_parser`.

## Control flow
- `x509_get_sig_params()` first computes a SHA-256 over the TBS for blacklist checks, then either reuses raw TBS bytes for algorithms that take data directly or hashes the TBS with the signature's declared hash algorithm.
- `x509_check_for_self_signed()` compares raw subject and issuer encodings, checks optional key identifiers, and verifies the self-signature unless unsupported crypto blocks it.
- `x509_key_preparse()` calls `x509_cert_parse()`, rejects blacklisted certs, builds a user-visible description from subject plus SKID/serial, allocates `struct asymmetric_key_ids`, and transfers ownership of `pub`, `sig`, `id`, and `skid` into the preparsed payload.
- Module init/exit register the parser under the name `x509`.

## Dependencies
- Certificate parser from `x509_cert_parser.c`.
- Public-key subtype from `public_key.c`.
- Blacklist lookup from system keyring support.
- Hashing via the shash API.

## Integration points
- Plugged into `asymmetric_type.c` as the X.509 parser.
- Supplies the key objects that later participate in PKCS#7 verification, trusted keyrings, and key restrictions.

## Risks
- Blacklist handling and self-signed detection directly affect trust decisions.
- Parser output is transformed into key IDs used throughout the rest of the subsystem, so description or ID construction bugs would have broad impact.
- Unsupported signature crypto is preserved as a non-fatal state for some use cases, which callers must handle carefully.

## Test/build signals
- Build signal: part of `x509_key_parser.o`.
- Runtime signal: exports `x509_get_sig_params` and `x509_check_for_self_signed`; registers the `x509` parser at module init.
- Indirect test signal: foundational to the FIPS selftests and PKCS#7/X.509 verification paths.
