# Research: sources/linux/fs/9p/Kconfig

## Purpose
Defines configuration for the Linux 9P filesystem client.

## Important APIs/data structures
Symbols are `9P_FS`, `9P_FSCACHE`, `9P_FS_POSIX_ACL`, and `9P_FS_SECURITY`. `9P_FS` depends on `NET_9P` and selects `NETFS_SUPPORT`; ACL support selects `FS_POSIX_ACL`.

## Control flow
Kconfig first enables the 9P filesystem as tristate support, then conditionally exposes cache and POSIX ACL options when 9P is enabled. Security-label xattrs are a separate bool depending on 9P.

## Dependencies
Depends on net/9p transport/client support, FS-Cache availability for persistent cache, POSIX ACL core, and security xattr consumers.

## Integration points
Controls the objects selected by `fs/9p/Makefile` and feature branches in ACL, cache, xattr, and VFS code.

## Risks
FSCACHE dependency differs for module versus built-in combinations, so invalid mixed builds must be prevented. ACL/security settings change user-visible xattr and permission behavior.

## Test/build signals
Build signals are object inclusion for `9p.o`, `cache.o`, and `acl.o`. Runtime signals are mount support, optional FS-Cache cookies, POSIX ACL behavior, and security xattr handlers.
