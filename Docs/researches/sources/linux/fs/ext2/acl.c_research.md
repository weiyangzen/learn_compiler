# Research: sources/linux/fs/ext2/acl.c

## Purpose
This file implements ext2 POSIX ACL serialization, deserialization, lookup, update, and new-inode ACL initialization. ACLs are stored as ext2 extended attributes and converted to/from the generic kernel `struct posix_acl` representation.

## Important APIs/Data Structures
- `ext2_acl_from_disk()` converts an on-disk ACL blob with `ext2_acl_header` and entries into a `struct posix_acl`.
- `ext2_acl_to_disk()` converts a generic POSIX ACL into ext2's little-endian xattr payload format.
- `ext2_get_acl()` is the inode operation hook for reading access/default ACLs from xattrs.
- `ext2_set_acl()` updates ACL xattrs and, for access ACLs, may adjust inode mode through `posix_acl_update_mode()`.
- `ext2_init_acl()` creates inherited ACLs for a newly allocated inode using `posix_acl_create()`.

## Control Flow
Reads map the requested ACL type to the corresponding xattr index, query the xattr size, allocate a buffer if data exists, load the value, and parse it with `ext2_acl_from_disk()`. Missing xattr data yields `NULL`; malformed data yields an error pointer.

Writes validate ACL type, reject default ACLs on non-directories unless clearing, serialize the ACL if present, call `ext2_xattr_set()`, free the temporary buffer, and update the VFS ACL cache on success. Public `ext2_set_acl()` additionally updates `i_mode`, ctime, and dirty state when an access ACL changes permissions.

New inode initialization derives default and access ACLs from the parent and writes them with the private setter, or clears inode ACL caches when none are inherited.

## Dependencies
This file depends on `ext2.h`, `xattr.h`, and `acl.h`; generic POSIX ACL helpers; slab allocation; and ext2 xattr get/set operations. It uses init user namespace UID/GID conversions when serializing ACL user/group entries.

## Integration Points
- `ext2_file_inode_operations`, `ext2_dir_inode_operations`, and `ext2_special_inode_operations` install `ext2_get_acl` and `ext2_set_acl`.
- `ext2_new_inode()` calls `ext2_init_acl()` after quota allocation and before security initialization.
- ACL storage is backed by xattr indexes `EXT2_XATTR_INDEX_POSIX_ACL_ACCESS` and `EXT2_XATTR_INDEX_POSIX_ACL_DEFAULT`.

## Risks
- ACL blob parsing must validate sizes, tags, and exact end position; otherwise malformed xattrs could corrupt ACL interpretation.
- UID/GID conversion uses `init_user_ns`, so idmapped mount arguments are not used in these conversions.
- Updating access ACLs can modify inode mode; failure ordering must avoid caching or dirtying a mode update when xattr storage fails.
- Default ACLs on non-directories must remain rejected to preserve POSIX semantics.

## Test/Build Signals
- Built only when `CONFIG_EXT2_FS_POSIX_ACL` is enabled.
- Tests should cover ACL get/set/remove for access and default ACLs, malformed xattr payloads, default ACL rejection on regular files, mode updates from ACL changes, and inheritance during file/directory creation.
- Build also requires xattr support because ACL data is stored as extended attributes.
