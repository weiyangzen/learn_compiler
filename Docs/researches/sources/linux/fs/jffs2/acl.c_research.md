# Research: sources/linux/fs/jffs2/acl.c

## Purpose
This file implements POSIX ACL support for JFFS2 on top of JFFS2 extended attributes. It converts ACLs between Linux `struct posix_acl` objects and the compact on-medium JFFS2 ACL format, reads and writes ACL xattrs, updates inode mode bits for access ACLs, and initializes inherited ACLs during inode creation.

## Important APIs and Data Structures
Public functions are `jffs2_get_acl()`, `jffs2_set_acl()`, `jffs2_init_acl_pre()`, and `jffs2_init_acl_post()`. Internal conversion helpers are `jffs2_acl_size()`, `jffs2_acl_count()`, `jffs2_acl_from_medium()`, `jffs2_acl_to_medium()`, and `__jffs2_set_acl()`. The on-medium structures are `struct jffs2_acl_header`, `struct jffs2_acl_entry_short`, and `struct jffs2_acl_entry`, while VFS-facing state uses `struct posix_acl`, inode ACL caches, ACL tags, user/group IDs, and JFFS2 xattr prefixes for access/default ACLs.

## Control Flow
`jffs2_get_acl()` rejects RCU lookup, maps the requested ACL type to an xattr prefix, queries the xattr length, reads the value if present, and decodes it. `jffs2_set_acl()` maps access or default ACLs, updates inode mode and ctime through `jffs2_do_setattr()` when an access ACL changes permissions, rejects default ACLs on non-directories, writes the serialized ACL xattr, and updates the inode ACL cache. Inode creation calls `jffs2_init_acl_pre()` to compute inherited ACLs and cache them before the inode is fully written, then `jffs2_init_acl_post()` persists cached default and access ACLs as xattrs.

## Dependencies
The file depends on POSIX ACL helpers, JFFS2 xattr get/set functions, JFFS2 endian conversion types, VFS inode/dentry/mode helpers, user namespace ID conversion through `init_user_ns`, MTD/JFFS2 headers, and memory allocation APIs.

## Integration Points
`acl.h` declares these functions or compiles them away depending on `CONFIG_JFFS2_FS_POSIX_ACL`, and the Makefile only includes `acl.o` for that symbol. VFS inode operations use `jffs2_get_acl` and `jffs2_set_acl` hooks. JFFS2 inode creation paths call the pre/post initialization helpers so ACL inheritance is reflected both in cached inode state and persistent xattrs.

## Risks
Malformed xattr payloads can have invalid sizes, versions, tags, or trailing bytes and must return `-EINVAL`. Conversion through `init_user_ns` assumes the on-medium ACL IDs are stored as raw 32-bit IDs. Access ACL changes must keep `i_mode` synchronized or permission checks diverge from stored ACLs. Default ACLs on non-directories must be rejected to preserve POSIX semantics. Allocation failures propagate as `-ENOMEM`.

## Test and Build Signals
Build coverage requires `CONFIG_JFFS2_FS_XATTR` and `CONFIG_JFFS2_FS_POSIX_ACL`, with `acl.o` linked into `jffs2.o`. Runtime signals include successful `getfacl`/`setfacl` behavior on JFFS2, inherited ACLs on newly created files and directories, correct mode-bit changes when setting access ACLs, no ACL xattr persisted for absent ACLs, and `-ECHILD` from RCU ACL lookup.
