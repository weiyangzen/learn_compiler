# Research: sources/linux/crypto/asymmetric_keys/pkcs7_parser.c

## Purpose
Parses ASN.1 PKCS#7/CMS signed-data messages into an internal `struct pkcs7_message` representation, including embedded certificates, signed-info records, detached or embedded content metadata, and authenticated attributes.

## Important APIs/data structures
- `struct pkcs7_parse_context`: transient decoder state, including the current message, current signer info, cached certificates, last OID, and signer identification fields.
- `struct pkcs7_message` and `struct pkcs7_signed_info` from `pkcs7_parser.h`.
- Public APIs: `pkcs7_parse_message()`, `pkcs7_free_message()`, `pkcs7_get_content_data()`.
- Decoder callbacks for digest algorithm, pkey algorithm, content type, certificates, authenticated attributes, issuer/serial/SKID, and signature bytes.

## Control flow
- `pkcs7_parse_message()` allocates a message, an initial signer record, and a signature object, then invokes the generated `pkcs7_decoder`.
- Decoder callbacks accumulate certificates into a temporary list, assign message content metadata, and fill the current `pkcs7_signed_info`.
- `pkcs7_note_signed_info()` finalizes one signer by constructing its authority key identifier from issuer+serial or SKID, links it into the message list, and allocates a fresh signer object for the next entry.
- After decoding, `pkcs7_check_authattrs()` enforces consistency: either all signers use authenticated attributes or none do, and algorithms that take raw data are normalized to `hash_algo = "none"` when appropriate.
- `pkcs7_free_message()` recursively frees signer records and embedded certificates.

## Dependencies
- Generated ASN.1 decoder from `pkcs7.asn1.h`.
- X.509 parser support from `x509_cert_parser.c` and `x509_parser.h`.
- OID registry and public-key signature structures.

## Integration points
- Supplies parsed messages to `pkcs7_verify.c` for digest/signature validation and to `pkcs7_trust.c` for trust-chain evaluation.
- Can expose embedded content via `pkcs7_get_content_data()` to higher-level verification callers.
- Embedded X.509 certificates are parsed with the same certificate stack used elsewhere in the directory.

## Risks
- PKCS#7/CMS version handling, authenticated-attribute rules, and Authenticode-specific exceptions are policy-sensitive.
- The parser relies on exact OID-to-algorithm mappings; unsupported algorithms surface as `-ENOPKG`.
- Signer finalization allocates chained structures incrementally; failures mid-stream depend on cleanup correctness.

## Test/build signals
- Build signal: part of the `pkcs7_message.o` composite when `CONFIG_PKCS7_MESSAGE_PARSER` is enabled.
- Runtime signal: exports `pkcs7_parse_message`, `pkcs7_free_message`, and `pkcs7_get_content_data`.
- Indirectly exercised by PKCS#7 selftests, PE verification, and the PKCS#7 test key type.
