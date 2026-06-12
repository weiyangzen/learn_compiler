# Research: sources/linux/security/integrity/evm/evm_main.c

## Purpose
This file implements EVM's LSM hooks and core verification policy for protecting file metadata and security xattrs with HMACs or signatures.

## Important APIs/data structures
- Global `evm_initialized` tracks key/cert/setup/write-permission state.
- `evm_config_default_xattrnames[]` seeds protected xattrs for SELinux, Smack, AppArmor, IMA, and capabilities.
- `evm_verifyxattr()` is exported to verify a requested protected xattr.
- `evm_read_protected_xattrs()` exports protected xattr names, lengths, or values for templates.
- LSM hooks cover setattr, xattr set/remove, ACL changes, inode security init/allocation, file release, and path mknod.
- `evm_blob_sizes` reserves per-inode `struct evm_iint_cache` and one xattr slot.

## Control flow
Initialization builds the protected xattr list, parses `evm=fix` unless secure boot forbids it, creates the EVM keyring, and registers securityfs controls. Verification reads `security.evm`, interprets HMAC or signature types, recalculates expected digest material, verifies signatures through the EVM keyring, and caches pass/fail status in the inode blob. Pre-change hooks deny unsafe metadata/xattr/ACL changes unless EVM status is valid or an exception applies; post-change hooks reset cached status and recalculate HMACs. New regular files are marked to permit initial labeling.

## Dependencies
The file depends on VFS xattrs, EVM crypto helpers, integrity audit, signature keyrings, LSM hook registration, POSIX ACL helpers, filesystem flags for unsupported HMAC/signatures, and securityfs setup.

## Integration points
IMA calls `evm_verifyxattr()`, `evm_fix_hmac()`, `evm_revalidate_status()`, and metadata-change helpers during appraisal. VFS/LSM invokes registered EVM hooks around metadata and xattr operations. EVM securityfs controls update `evm_initialized`.

## Risks
Policy has many exception paths: fix mode, new files, pseudo filesystems, immutable portable signatures, HMAC-disabled setup complete, and unsupported filesystems. Incorrect status caching can permit stale metadata; stacked filesystems need metadata-inode change detection. Portable signatures are intentionally immutable and prevent EVM xattr transformation.

## Test/build signals
Runtime tests should exercise HMAC verification, xattr mutation denial, post-change HMAC refresh, portable signature behavior, fix mode, ACL handling, and overlay/stacked filesystem metadata changes. Build signals include successful LSM hook registration and securityfs creation.
