# Research: sources/linux/crypto/asymmetric_keys/pkcs7_parser.h

## Purpose
Defines the internal parsed representation of PKCS#7 messages and signer information used across parsing, verification, and trust-validation files in this directory.

## Important APIs/data structures
- `struct pkcs7_signed_info`:
  - links signers in a list,
  - points at a matched signer certificate,
  - tracks unsupported-crypto and blacklist state,
  - stores message-digest and authenticated-attribute data,
  - carries a `struct public_key_signature *sig`.
- `struct pkcs7_message`:
  - holds certificate and CRL lists,
  - stores all signer infos,
  - records PKCS#7/CMS version,
  - remembers content type and content data pointer/length,
  - tracks whether authenticated attributes are present.
- Debug macros `kenter()` and `kleave()`.

## Control flow
- No runtime control flow is implemented here.
- The parser fills these structures, the verifier annotates them with signer/unsupported state, and trust validation consults the same fields.

## Dependencies
- Depends on `crypto/pkcs7.h`, `linux/oid_registry.h`, and `x509_parser.h`.
- Relies on `struct public_key_signature` and `struct x509_certificate`.

## Integration points
- Shared by `pkcs7_parser.c`, `pkcs7_verify.c`, and `pkcs7_trust.c`.
- Defines the memory ownership boundaries that `pkcs7_free_message()` later tears down.

## Risks
- This header encodes cross-file invariants such as how `auth_ids`, `authattrs`, and `data_type` are interpreted.
- Incorrect field assumptions across compilation units would cause subtle verification or trust bugs.

## Test/build signals
- Build signal: internal header for the entire PKCS#7 subsystem in this subset.
- No standalone tests or runtime hooks.
