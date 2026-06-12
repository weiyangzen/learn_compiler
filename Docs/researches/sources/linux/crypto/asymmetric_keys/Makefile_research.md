# Research: sources/linux/crypto/asymmetric_keys/Makefile

## Purpose
Defines how the asymmetric-key subsystem is assembled from parser, verifier, and selftest objects, including generated ASN.1 decoder sources.

## Important APIs/data structures
- Composite objects:
  - `asymmetric_keys.o` from `asymmetric_type.o`, `restrict.o`, `signature.o`.
  - `x509_key_parser.o` from X.509 parser/loader/public-key pieces plus generated ASN.1 decoders.
  - `pkcs8_key_parser.o` and `pkcs7_message.o` from their respective parser stacks.
  - `verify_signed_pefile.o` from PE verifier and Microsoft code-signing parser pieces.
- Generated-source rules for `x509.asn1`, `x509_akid.asn1`, `pkcs8.asn1`, `pkcs7.asn1`, and `mscode.asn1`.

## Control flow
- The file is build orchestration only: `obj-$(CONFIG_...)` selections choose which composites are emitted.
- Parser objects depend on generated `.asn1.h` headers; the explicit dependency rules ensure the decoders exist before compilation.
- Selftest object composition is conditional on FIPS selftest sub-options.

## Dependencies
- Consumes Kconfig symbols from `asymmetric_keys/Kconfig`.
- Depends on the kernel ASN.1 code-generation flow for `.asn1.c` / `.asn1.h` artifacts.

## Integration points
- Binds the source files in this subset into their final modules or built-in objects.
- Reveals architectural grouping: base key type, X.509 parser, PKCS#8 parser, PKCS#7 message parser, test key type, and signed PE verification are separate build units.

## Risks
- The line `$(obj)/pkcs8-asn1.o` differs from the surrounding `pkcs8.asn1` naming convention; it is worth treating as a build-surface detail when tracing generated outputs.
- Generated ASN.1 rules mean parser build failures can stem from missing generated sources rather than C-only issues.

## Test/build signals
- Build signal: primary compilation map for every listed asymmetric-keys source file.
- Test signal: `x509_selftest-y` is only linked when `CONFIG_FIPS_SIGNATURE_SELFTEST` is enabled.
- Cleanup signal: `clean-files += pkcs8.asn1.c pkcs8.asn1.h` marks generated artifacts for removal.
