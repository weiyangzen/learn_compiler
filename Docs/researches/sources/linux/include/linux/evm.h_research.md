# Research: sources/linux/include/linux/evm.h

## Purpose
Declares the Extended Verification Module interface for protecting and verifying file metadata/xattrs.

## Important APIs/Data Structures
APIs include `evm_set_key()`, `evm_verifyxattr()`, `evm_fix_hmac()`, `evm_inode_init_security()`, `evm_revalidate_status()`, `evm_protected_xattr_if_enabled()`, `evm_read_protected_xattrs()`, `evm_metadata_changed()`, and optional `posix_xattr_acl()`.

## Control Flow
With `CONFIG_EVM`, integrity and filesystem paths verify protected xattrs, initialize security xattrs on inode creation, update/fix HMACs, and revalidate metadata state after changes. Without EVM, stubs return unsupported, unknown, false, or success as appropriate.

## Dependencies
Includes `linux/integrity.h` and `linux/xattr.h`, with POSIX ACL behavior conditional on `CONFIG_FS_POSIX_ACL`.

## Integration Points
Integrates with Linux integrity subsystem, IMA/EVM policy, filesystem xattr operations, inode security initialization, and metadata-change detection.

## Risks
Stub behavior differs by function and config, so callers must not assume enforcement when EVM is disabled. Protected xattr lists and canonical formatting must match verification expectations.

## Test/Build Signals
Signals include EVM/IMA xattr verification tests, key setup paths, inode creation security xattrs, metadata-change invalidation, and builds with EVM, integrity-only, and no-integrity configs.
