# Research: sources/linux/crypto/asymmetric_keys/x509_cert_parser.c

## Purpose
Parses DER/BER X.509 certificates into an internal `struct x509_certificate`, including subject/issuer names, key material, signature metadata, validity times, extensions, authority identifiers, and self-signed detection support.

## Important APIs/data structures
- `struct x509_parse_context`: decoder state containing the certificate under construction, raw key data, parameter bytes, OID tracking, name-fragment offsets, and raw authority-key-identifier data.
- Public APIs: `x509_cert_parse()`, `x509_free_certificate()`, `x509_decode_time()`.
- Key decoder callbacks:
  - OID and TBS capture,
  - signature algorithm selection,
  - subject/issuer fabrication,
  - key extraction and parameter capture,
  - extension processing for SKID, AKID, basic constraints, and key usage,
  - time decoding for validity windows.

## Control flow
- `x509_cert_parse()` allocates the certificate, public key, signature wrapper, and parse context, then runs the generated `x509_decoder`.
- If an AuthorityKeyIdentifier extension was captured, it runs the separate `x509_akid_decoder` over that raw subobject.
- Parsed key and parameter bytes are copied into `cert->pub`, then `x509_get_sig_params()` prepares signature bytes and hashed TBS data.
- The file generates the certificate ID from issuer+serial, then calls `x509_check_for_self_signed()`.
- Name construction combines CN/O/email fragments into stable issuer and subject strings.
- `x509_process_extension()` maps certificate extensions into key flags and authority identifiers used later for trust and restriction checks.

## Dependencies
- Generated ASN.1 decoders from `x509.asn1.h` and `x509_akid.asn1.h`.
- Public-key and signature helpers from the asymmetric/public-key stack.
- OID registry and time conversion helpers.

## Integration points
- Feeds parsed certificates into PKCS#7 parsing, X.509 key instantiation, trust evaluation, and keyring restrictions.
- Produces the `struct x509_certificate` contract consumed by `x509_public_key.c` and `pkcs7_verify.c`.

## Risks
- Certificate parsing is security-sensitive and highly stateful; extension semantics directly affect trust and key-usage policy.
- The file supports multiple algorithm families and time encodings, so unsupported or malformed combinations must fail consistently.
- Authority-key-identifier and self-signed detection logic influence chain building in later verification stages.

## Test/build signals
- Build signal: core of the `x509_key_parser.o` composite.
- Runtime signal: exports `x509_cert_parse`, `x509_free_certificate`, and `x509_decode_time`.
- Indirect test signal: exercised by PKCS#7 verification, X.509 key instantiation, and the FIPS selftests.
