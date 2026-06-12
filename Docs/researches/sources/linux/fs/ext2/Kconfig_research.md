# Research: sources/linux/fs/ext2/Kconfig

## Purpose
This Kconfig file defines the configuration surface for the deprecated ext2 filesystem driver and its optional extended attribute, POSIX ACL, and security-label features.

## Important APIs/Data Structures
- `CONFIG_EXT2_FS` is a tristate option for building ext2 support and selects `BUFFER_HEAD` and `FS_IOMAP`.
- `CONFIG_EXT2_FS_XATTR` enables extended attributes and depends on ext2.
- `CONFIG_EXT2_FS_POSIX_ACL` enables ACL support, depends on xattrs, and selects `FS_POSIX_ACL`.
- `CONFIG_EXT2_FS_SECURITY` enables security label xattr handlers and depends on xattrs.

## Control Flow
There is no runtime flow. Configuration selection controls which ext2 objects and feature-specific code are compiled by the ext2 Makefile and preprocessor conditionals in headers such as `acl.h`.

## Dependencies
The driver depends on buffer-head based block I/O and iomap support. ACL support depends on xattr support and the generic POSIX ACL subsystem. Security labels also depend on xattr support so LSMs can store labels as extended attributes.

## Integration Points
The symbols defined here feed the ext2 Makefile and C conditionals. They also communicate driver status to users: ext2 is marked deprecated due to timestamp limitations beyond 2038, and users are advised to use the ext4 driver for compatible non-journal/non-extent filesystems with better timestamp support.

## Risks
Misconfiguring the feature dependencies can produce missing symbol errors or silently omit xattr-backed ACL/security behavior. Enabling the base driver keeps a deprecated filesystem available; the help text warns that it is mainly retained as a simple reference for filesystem developers.

## Test/Build Signals
- `CONFIG_EXT2_FS=y/m` should compile the base ext2 object set.
- Enabling `CONFIG_EXT2_FS_POSIX_ACL` should also select `FS_POSIX_ACL` and include `acl.o`.
- Enabling `CONFIG_EXT2_FS_SECURITY` or `CONFIG_EXT2_FS_XATTR` should include their respective xattr objects through the Makefile.
- A disabled base driver should prevent dependent feature options from being selected.
