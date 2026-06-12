# Research: sources/linux/security/integrity/evm/Kconfig

## Purpose
This Kconfig file defines Extended Verification Module options for protecting security extended attributes with HMACs or signatures.

## Important APIs/data structures
- `CONFIG_EVM` enables EVM and selects keys, encrypted keys, HMAC/SHA1 crypto, hash info, and security path hooks.
- `CONFIG_EVM_ATTR_FSUUID` includes filesystem UUID in HMAC calculation.
- `CONFIG_EVM_EXTRA_SMACK_XATTRS` expands the protected Smack xattr list.
- `CONFIG_EVM_ADD_XATTRS` allows runtime addition of protected xattrs through securityfs.
- `CONFIG_EVM_LOAD_X509` and `CONFIG_EVM_X509_PATH` configure loading an EVM X.509 cert.

## Control flow
All options depend directly or indirectly on `CONFIG_EVM`. Optional features select or expose behavior used by `evm_main.c`, `evm_crypto.c`, and `evm_secfs.c`.

## Dependencies
The configuration depends on integrity trust keyrings for X.509 loading, Smack for extra Smack xattrs, and core crypto/key subsystems selected by EVM.

## Integration points
Symbols feed `evm/Makefile`, protected xattr list construction, HMAC input format, securityfs runtime xattr management, and EVM keyring initialization.

## Risks
Changing HMAC input options such as FSUUID or extra xattrs requires relabeling existing EVM-labeled filesystems. Enabling runtime xattr additions changes the protected metadata contract and must be coordinated with labels/signatures.

## Test/build signals
Build signals are selected object files and crypto dependencies. Runtime signals include EVM initialization logs listing protected xattrs and HMAC attribute flags.
