# Research: sources/linux/certs/extract-cert.c

## Purpose
Host-side utility that extracts X.509 certificates in DER form from PEM files or PKCS#11 URIs and writes them into build artifacts consumed by the kernel certificate embedding rules.

## Important APIs/Data Structures
- `main(int argc, char **argv)`: parses source/destination arguments and dispatches load paths.
- `write_cert()`: appends one DER-encoded X.509 certificate to the output BIO.
- `load_cert_pkcs11()`: resolves a certificate from a PKCS#11 provider or legacy engine path depending on OpenSSL version.
- Global state: `wb`, `cert_dst`, `verbose`, and optional `key_pass`.

## Control Flow
`main()` initializes OpenSSL, checks `KBUILD_VERBOSE`, optionally reads a PKCS#11 PIN from `KBUILD_SIGN_PIN`, and expects exactly two user arguments. An empty source path creates an empty output file. A `pkcs11:` source triggers `load_cert_pkcs11()`, which either uses OpenSSL 3 provider/store APIs or the legacy `pkcs11` engine to resolve a certificate object. Any other source is treated as a PEM file and read in a loop with `PEM_read_bio_X509()`, writing every certificate encountered to the destination in DER form until a clean `NO_START_LINE` termination is seen after at least one cert. Verbose mode prints subject names as each certificate is extracted.

## Dependencies
- Host OpenSSL libraries and optional PKCS#11 provider/engine support.
- Shared helper header `ssl-common.h`.
- Environment variables supplied by the kernel build.

## Integration Points
- Invoked by `certs/Makefile` to build `signing_key.x509`, `x509_certificate_list`, and `x509_revocation_list`.
- Accepts either filesystem PEM inputs or PKCS#11 URIs, matching Kconfig/Makefile configuration flows.

## Risks
- Behavior differs significantly across OpenSSL major versions and compile-time engine/provider availability.
- PKCS#11 error handling depends on host library/provider configuration and may fail late or noisily.
- The utility appends all certificates from a PEM source, so input ordering affects the embedded certificate list.

## Test/Build Signals
- This is a host build tool; failures surface during kernel build generation steps.
- Regression coverage should include empty-input handling, multi-cert PEM files, PKCS#11 URIs, verbose logging, and OpenSSL 1.x/3.x code paths.
