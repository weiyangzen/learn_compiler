# Research: sources/linux/certs/system_keyring.c

## Purpose
Creates and manages the kernel’s builtin, secondary, machine, and platform trusted keyrings and provides PKCS#7 signature-verification helpers that consult those trust anchors and the revocation list.

## Important APIs/Data Structures
- Keyring creation/init: `system_trusted_keyring_init()`, `load_system_certificate_list()`, `load_module_cert()`.
- Trust restrictions: `restrict_link_by_builtin_trusted()`, `restrict_link_by_digsig_builtin()`, `restrict_link_by_builtin_and_secondary_trusted()`, `restrict_link_by_digsig_builtin_and_secondary()`, `restrict_link_by_builtin_secondary_and_machine()`.
- Keyring wiring: `add_to_secondary_keyring()`, `set_machine_trusted_keys()`, `set_platform_trusted_keys()`.
- Verification APIs: `verify_pkcs7_message_sig()` and exported `verify_pkcs7_signature()`.
- Global keyring pointers: `builtin_trusted_keys`, `secondary_trusted_keys`, `machine_trusted_keys`, `platform_trusted_keys`.

## Control Flow
At device-init time, the file allocates the builtin trusted keyring and, when configured, a secondary trusted keyring with a restriction callback that only allows certificates vouched for by trusted signers. Optional machine and platform keyrings are later linked or recorded through setter functions. A late initcall loads the compiled-in certificate list into the builtin ring, with `CONFIG_MODULE_SIG` deciding whether module-signing certs are included in that pass or reserved for `load_module_cert()`. For PKCS#7 verification, `verify_pkcs7_message_sig()` optionally supplies detached data, verifies message structure and signature semantics, checks the revocation list, resolves which trusted keyring set to use, validates the trust chain, and optionally exposes embedded content to a caller callback.

## Dependencies
- Kernel keyring, credential, and verification subsystems.
- PKCS#7 parser/validator.
- Embedded certificate blobs from `system_certificates.S`.
- Optional revocation-list integration via `is_key_on_revocation_list()`.

## Integration Points
- Central trust anchor for module signing, integrity appraisal, and any subsystem that calls `verify_pkcs7_signature()`.
- Secondary and machine keyring linkage lets platform or firmware-provided certificates extend trust under explicit restrictions.
- Consumed indirectly by `blacklist.c` for authenticated blacklist updates and revocation decisions.

## Risks
- Keyring misconfiguration can unintentionally broaden trust, especially when secondary and machine keyrings are linked.
- Verification behavior depends on special sentinel values for `trusted_keys`, so callers must pass the documented selectors correctly.
- Initialization failures panic because trusted-key infrastructure is considered security-critical.

## Test/Build Signals
- Build depends on key, asymmetric, X.509, and PKCS#7 subsystems plus relevant Kconfig combinations.
- Regression tests should cover builtin-only trust, secondary-key additions, machine/platform keyring selection, revocation rejection, detached-data verification, and content-callback handling.
