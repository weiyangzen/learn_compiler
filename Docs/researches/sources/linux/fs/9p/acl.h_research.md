# Research: sources/linux/fs/9p/acl.h

## Purpose
Declares the 9P ACL interface and provides stubs when POSIX ACL support is disabled.

## Important APIs/data structures
Exports prototypes for ACL get/set, chmod, create ACL setup, mode derivation, and ACL release helpers. When `CONFIG_9P_FS_POSIX_ACL` is off, inode-operation hooks become `NULL` and helper calls return success/no-op.

## Control flow
Compile-time conditionals choose between real ACL implementation and no-op behavior. There is no independent runtime flow.

## Dependencies
Depends on POSIX ACL types, inode/dentry/fid types available to includers, and `CONFIG_9P_FS_POSIX_ACL`.

## Integration points
Included by 9P inode/super/xattr code so common paths can call ACL helpers without local ifdefs.

## Risks
Stubs must preserve caller expectations; returning success when disabled means callers proceed without ACL enforcement. Hook macros must match VFS operation signatures.

## Test/build signals
Build signals are successful 9P builds with ACL enabled and disabled.
