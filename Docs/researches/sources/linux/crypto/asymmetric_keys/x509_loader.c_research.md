# Research: sources/linux/crypto/asymmetric_keys/x509_loader.c

## Purpose
Loads a concatenated list of DER X.509 certificates into a keyring by slicing the byte stream into individual ASN.1 `SEQUENCE` objects and creating built-in asymmetric keys for each one.

## Important APIs/data structures
- `x509_load_certificate_list()`: sole exported helper.
- Uses `key_create_or_update()` with the `asymmetric` key type and built-in allocation flags.

## Control flow
- Iterates from the start of the certificate blob to the end.
- For each entry it checks for a minimum DER `SEQUENCE` header, extracts the 16-bit length, and validates bounds.
- It then calls `key_create_or_update()` on the target keyring with `KEY_ALLOC_BUILT_IN` and `KEY_ALLOC_BYPASS_RESTRICTION`.
- Success logs the loaded certificate description; malformed input falls through to `dodgy_cert`.
- Notably, both the success path and the `dodgy_cert` path return `0`, with malformed input only logging an error.

## Dependencies
- Kernel keyring API and the `asymmetric` key type.
- Assumes certificates are presented as simple concatenated DER blobs.

## Integration points
- Used by the FIPS selftest harness to load embedded cert vectors.
- Suitable for boot-time or built-in trusted certificate provisioning flows.

## Risks
- The parser assumes certificate lengths are encoded in the specific `0x30 0x82` long-form style; other DER length encodings are not accepted.
- Returning `0` even after `dodgy_cert` logging means callers must rely on logs rather than status to detect malformed lists.

## Test/build signals
- Build signal: part of `x509_key_parser.o`.
- Runtime signal: exports `x509_load_certificate_list`.
- Indirect test signal: used directly by `selftest.c`.
