# Research: sources/linux/security/integrity/ima/Kconfig

## Purpose
This Kconfig file defines IMA measurement, appraisal, policy, hash, template, keyring, kexec, and boot-policy options.

## Important APIs/data structures
- `CONFIG_IMA` enables the IMA LSM/integrity subsystem and selects securityfs, crypto, TPM, and audit support.
- Template choices set `CONFIG_IMA_DEFAULT_TEMPLATE` to `ima-ng` or `ima-sig`.
- Hash choices set `CONFIG_IMA_DEFAULT_HASH`.
- Appraisal options include build-time policy requirements, boot parameter support, modsig support, X.509 loading, and signed init.
- Key options include asymmetric-key measurement, early boot key queueing, IMA blacklist keyring, and trust expansion to builtin/secondary keyrings.
- `CONFIG_IMA_KEXEC` and `CONFIG_IMA_KEXEC_EXTRA_MEMORY_KB` control measurement-list carryover across kexec.

## Control flow
Options are nested under `if IMA`. Choices define default template and hash algorithm. Appraisal and architecture policy options depend on asymmetric key support and relevant kernel signature features. Hidden/default options enable key measurement and secure/trusted boot policy support when dependencies are met.

## Dependencies
IMA depends on security path hooks, securityfs, crypto, TPM support, and optional audit/LSM rule support. Appraisal relies on integrity asymmetric keys, trusted keyrings, module signature parsing, and platform policy support.

## Integration points
These symbols drive `ima/Makefile`, runtime policy defaults, boot parameter parsing, keyring initialization, X.509 loading, kexec persistence, secure boot rules, and securityfs policy behavior.

## Risks
Build-time appraisal policies can prevent boot or module/firmware loading if signatures are missing. Template/hash changes affect measurement-list verifier compatibility. Enabling duplicate measurements by disabling the hash table can grow logs significantly.

## Test/build signals
Kconfig resolution should select required crypto/TPM objects. Runtime tests should verify selected default template/hash, securityfs policy read/write permissions, appraisal enforcement modes, and kexec buffer behavior when configured.
