# Research: sources/linux/security/keys/trusted-keys/Makefile

## Purpose
Builds the `trusted.o` composite object and conditionally adds provider implementations according to trusted-key Kconfig symbols.

## Important APIs and Data Structures
- `obj-$(CONFIG_TRUSTED_KEYS) += trusted.o` creates the composite module/object.
- `trusted-y += trusted_core.o` is always included when trusted keys build.
- Provider objects include `trusted_tpm1.o`, `trusted_tpm2.o`, `tpm2key.asn1.o`, `trusted_tee.o`, `trusted_caam.o`, `trusted_dcp.o`, and `trusted_pkwm.o`.
- `trusted_tpm2.o` depends on generated `tpm2key.asn1.h`.

## Control Flow
Kbuild expands `trusted-$(CONFIG_...)` lines to include only enabled provider objects. TPM support pulls in both TPM 1 and TPM 2 helpers plus the ASN.1 decoder.

## Dependencies
Depends on Kbuild composite-object semantics and ASN.1 generated header support for TPM 2 key decoding.

## Integration Points
The object list must match declarations included by `trusted_core.c` through provider headers.

## Risks
Provider list drift can cause unresolved symbols in `trusted_core.c` or unused Kconfig options. The explicit ASN.1 header dependency is required to avoid build ordering races.

## Test/Build Signals
Build with each `CONFIG_TRUSTED_KEYS_*` combination. TPM builds should generate `tpm2key.asn1.h` before compiling `trusted_tpm2.o`.
