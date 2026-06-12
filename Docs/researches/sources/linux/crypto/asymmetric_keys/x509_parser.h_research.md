# Research: sources/linux/crypto/asymmetric_keys/x509_parser.h

## Purpose
Defines the internal X.509 certificate structure shared by parser, verification, and PKCS#7 code, and declares the cross-file X.509 helper APIs.

## Important APIs/data structures
- `struct x509_certificate`:
  - linked-list chaining and signer linkage,
  - `pub` and `sig` payloads,
  - blacklist hash and name strings,
  - multiple key identifiers (`id`, `skid`),
  - validity window, raw TBS/signature/issuer/subject fields,
  - state flags such as `seen`, `verified`, `self_signed`, `unsupported_sig`, `blacklisted`.
- Declares:
  - `x509_free_certificate()`
  - `x509_cert_parse()`
  - `x509_decode_time()`
  - `x509_get_sig_params()`
  - `x509_check_for_self_signed()`
- Provides a `DEFINE_FREE` helper for scoped cleanup.

## Control flow
- No logic is implemented here.
- The structure fields are progressively filled by `x509_cert_parser.c`, then interpreted by `x509_public_key.c`, `pkcs7_parser.c`, `pkcs7_verify.c`, and trust code.

## Dependencies
- Public key and asymmetric key structures, SHA-256 definitions, and time types.

## Integration points
- Central shared contract for all X.509-related source files in the subset.
- Also embedded within PKCS#7 message parsing through signer and certificate lists.

## Risks
- Cross-file correctness depends on consistent interpretation of fields like `id`, `skid`, `auth_ids`, and state flags.
- The structure carries both parsed semantic fields and raw encoded slices; misuse of one vs the other can break verification.

## Test/build signals
- Build signal: internal X.509 header used across multiple asymmetric-key compilation units.
- No standalone runtime/test behavior.
