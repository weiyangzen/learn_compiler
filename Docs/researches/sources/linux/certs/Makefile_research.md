# Research: sources/linux/certs/Makefile

## Purpose
Builds the kernel’s certificate and revocation artifacts, generates signing keys when needed, validates blacklist-hash lists, extracts DER certificates from PEM or PKCS#11 inputs, and wires the resulting blobs into assembly objects.

## Important APIs/Data Structures
- Object selection rules for `system_keyring.o`, `system_certificates.o`, `blacklist.o`, `blacklist_hashes.o`, and `revocation_certificates.o`.
- Generated targets: `blacklist_hash_list`, `x509_certificate_list`, `signing_key.pem`, `signing_key.x509`, `x509_revocation_list`.
- Helper commands: `check_and_copy_blacklist_hash_list`, `extract_certs`, `gen_key`, `copy_x509_config`.
- Host program: `extract-cert`.

## Control Flow
The Makefile first chooses which certificate-related objects to build based on Kconfig. It then defines generation rules: blacklist hashes are validated by an AWK script and copied into a generated include file with a terminating `NULL`; trusted and revocation certificate lists are produced by running `extract-cert` over configured input files; default signing keys are auto-generated with OpenSSL when the config still points at `certs/signing_key.pem`; and PKCS#11 URIs are special-cased so only the certificate extractor, not standard prerequisite tracking, consumes them. Finally it wires these generated blobs into the assembly sources that embed them into the kernel image.

## Dependencies
- Kconfig symbols from `certs/Kconfig`.
- Host OpenSSL and pkg-config for certificate extraction and key generation.
- `check-blacklist-hashes.awk`, `extract-cert.c`, and static templates such as `default_x509.genkey`.

## Integration Points
- Produces the binary inputs consumed by `system_certificates.S`, `revocation_certificates.S`, and `blacklist_hashes.c`.
- Ensures module-signing certificates and trusted-key lists are available before linking the cert objects.
- The generated `signing_key.x509` also feeds module-signature trust loading in `system_keyring.c`.

## Risks
- Host-toolchain mismatches, missing libcrypto flags, or unsupported OpenSSL key types can break kernel builds.
- The PKCS#11 path relies on correct URI handling and host-side extractor support.
- Auto-generated keys are a convenience path but can hide accidental use of ephemeral signing identities in production builds.

## Test/Build Signals
- Strong build-time signal file: most failures show up during `make`, not runtime.
- Useful validation includes blacklist-hash syntax failures, PKCS#11 extraction, generated-key paths for each supported key type, and revocation-certificate embedding.
