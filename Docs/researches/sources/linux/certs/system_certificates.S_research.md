# Research: sources/linux/certs/system_certificates.S

## Purpose
Embeds built-in system certificates, module-signing certificates, and an optional reserved extra-certificate region into the kernel image, exporting symbols that runtime keyring code uses to load them.

## Important APIs/Data Structures
- Symbols `system_certificate_list`, `system_certificate_list_size`, `module_cert_size`.
- Labels `__cert_list_start`, `__module_cert_start`, `__module_cert_end`, `__cert_list_end`.
- Optional `system_extra_cert` and `system_extra_cert_used` when `CONFIG_SYSTEM_EXTRA_CERTIFICATE` is enabled.
- `.incbin` of `certs/signing_key.x509` and `certs/x509_certificate_list`.

## Control Flow
The assembly emits the module-signing certificate first, then any additional trusted certificates, all in init read-only data. When extra-certificate support is enabled it also reserves a zero-filled region of configurable size and exports an integer tracking how much of that region is used. Size symbols are emitted in 32-bit or 64-bit form based on kernel bitness so runtime loaders can distinguish the module-cert subset from the full certificate list.

## Dependencies
- Generated certificate blobs from `certs/Makefile`.
- Kconfig symbol `CONFIG_SYSTEM_EXTRA_CERTIFICATE`.

## Integration Points
- `system_keyring.c` uses these symbols to load builtin trusted certs and, conditionally, module-only certs.
- The reserved extra-certificate region supports post-build certificate injection workflows.

## Risks
- Ordering matters: module-signing certs are intentionally a prefix of the full list, and runtime code depends on `module_cert_size`.
- Size/config mismatches around the extra certificate region could break later injection tooling.

## Test/Build Signals
- Build/link success depends on generated certificate blobs existing.
- Runtime validation comes from successful trusted-keyring loading and correct module-cert subset loading for IMA/module-signing cases.
