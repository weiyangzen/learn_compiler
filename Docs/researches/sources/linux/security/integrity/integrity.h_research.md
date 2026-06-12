# Research: sources/linux/security/integrity/integrity.h
## Purpose
This internal integrity-subsystem header centralizes common IMA/EVM xattr formats, digest/signature structures, keyring identifiers, audit APIs, signature verification prototypes, and platform/machine keyring hooks.

## Important APIs/Data Structures
- `enum evm_ima_xattr_type`, `struct evm_ima_xattr_data`, and `struct evm_xattr` describe integrity xattr payload formats.
- `struct ima_digest_data`, `struct ima_max_digest_data`, `struct signature_v2_hdr`, and `struct ima_file_id` describe IMA digest and signature material.
- Keyring IDs include EVM, IMA, platform, and machine integrity keyrings.
- Conditional prototypes cover digital signature verification, modsig verification, X.509 loading, audit logging, and adding certificates to platform/machine keyrings.

## Control Flow
The header uses `#ifdef` blocks to provide real prototypes when features are enabled and inline no-op or `-EOPNOTSUPP` stubs when disabled. This lets callers compile across many integrity configurations.

## Dependencies
It depends on Linux integrity, secure boot, crypto hash, key, audit, and LSM headers. Several declarations are implemented outside the listed file subset, including signature verification, keyring initialization, and certificate loading.

## Integration Points
IMA, EVM, and platform certificate loaders include this header to share signature formats and keyring APIs. `integrity_audit.c` implements the audit declarations. Platform certificate files call `add_to_platform_keyring()` and `add_to_machine_keyring()` through these declarations.

## Risks
Packed structure layout is ABI-sensitive because xattrs and signatures are persistent data formats. The static assertions protect header grouping offsets but new members still need careful compatibility review. Stubbed functions can make feature-disabled builds silently skip verification or certificate loading by design.

## Test/Build Signals
Build matrix coverage across `CONFIG_INTEGRITY_SIGNATURE`, `CONFIG_INTEGRITY_ASYMMETRIC_KEYS`, `CONFIG_IMA_APPRAISE_MODSIG`, audit, platform keyring, and machine keyring options is essential. Runtime signals include successful xattr parsing, signature verification, audit logging, and platform/machine certificate loading where configured.
