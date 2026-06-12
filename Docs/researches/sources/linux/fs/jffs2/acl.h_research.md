# Research: sources/linux/fs/jffs2/acl.h

## Purpose
This header defines the on-medium JFFS2 ACL record layout and exposes the ACL helper interface to the rest of JFFS2. It also provides no-op or NULL stubs when POSIX ACL support is disabled.

## Important APIs and Data Structures
`struct jffs2_acl_entry` contains tag, permission, and ID fields for ACL entries that carry a user or group ID. `struct jffs2_acl_entry_short` stores tag and permission for owner/group/mask/other entries without an ID. `struct jffs2_acl_header` stores the ACL version and a flexible array of full entries. When `CONFIG_JFFS2_FS_POSIX_ACL` is enabled, the header declares `jffs2_get_acl()`, `jffs2_set_acl()`, `jffs2_init_acl_pre()`, and `jffs2_init_acl_post()`.

## Control Flow
There is no executable control flow in the enabled case beyond declarations. In the disabled case, the header maps ACL operations to `NULL` or zero-return macros so the rest of the filesystem can compile without ACL-specific code paths.

## Dependencies
The structure fields use JFFS2 endian-aware integer types such as `jint16_t` and `jint32_t`. The enabled prototypes depend on VFS ACL, inode, dentry, mount-idmap, and mode types provided by surrounding JFFS2 and kernel headers.

## Integration Points
`acl.c` implements the declared functions and serializes/deserializes these structures. JFFS2 inode and operation setup code can include this header and assign ACL hooks conditionally through the macros. The Makefile and Kconfig determine whether `acl.c` is compiled and whether these declarations or stubs are active.

## Risks
The header's `struct jffs2_acl_header` flexible array is declared as full ACL entries even though the serialized format may use short entries for the first four tag classes; conversion code must account for that mixed layout. Stub macros must match call-site expectations closely enough to avoid accidental dereferences or missing ACL initialization when ACL support is disabled.

## Test and Build Signals
Build signals include successful compilation both with `CONFIG_JFFS2_FS_POSIX_ACL=y` and with it disabled. With ACL support enabled, callers should resolve to real functions in `acl.c`; with support disabled, ACL hooks should be absent and create-time ACL initialization should be a zero-cost success path.
