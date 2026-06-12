# Research: sources/linux/fs/ext2/xattr.c

## Purpose
This file implements ext2 extended-attribute storage, lookup, listing, mutation, block sharing, block reference counting, cache management, hashing, and inode teardown for external EA blocks.

## Important APIs and Data Structures
Public APIs are `ext2_xattr_get()`, `ext2_xattr_set()`, `ext2_listxattr()`, `ext2_xattr_delete_inode()`, `ext2_xattr_create_cache()`, `ext2_xattr_destroy_cache()`, and `ext2_xattr_handlers`. The on-disk layout is described by `struct ext2_xattr_header` and `struct ext2_xattr_entry`. Internal helpers include `ext2_xattr_set2()`, `ext2_xattr_release_block()`, `ext2_xattr_cache_insert()`, `ext2_xattr_cache_find()`, `ext2_xattr_cmp()`, and `ext2_xattr_rehash()`.

## Control Flow
Get/list operations take `xattr_sem`, read the inode's `i_file_acl` block, validate the header and each entry, then locate or enumerate sorted entries. Set operations validate name/value sizes, initialize quotas, locate insertion or replacement position, clone shared blocks when needed, update entry/value layout, recompute hashes, and then call `ext2_xattr_set2()` to reuse a matching cached block, keep an exclusive block, or allocate a new one. Inode deletion validates the referenced xattr block and decrements its refcount or frees it.

## Dependencies
The implementation depends on buffer heads, `mbcache`, quotas, rw semaphores, Linux security/xattr APIs, and ext2 allocation/free routines. It uses `EXT2_SB(inode->i_sb)->s_ea_block_cache` that is created and destroyed by ext2 superblock setup/teardown.

## Integration Points
Namespace handlers in `xattr_user.c`, `xattr_trusted.c`, `xattr_security.c`, and POSIX ACL handlers route VFS xattr requests into this file. `ext2_xattr_update_super_block()` sets the on-disk ext_attr compatible feature and upgrades old revision superblocks when the first xattr block is allocated.

## Risks
The block layout is compact and sorted; offset, padding, or hash bugs can corrupt all xattrs on an inode. Shared EA blocks require careful buffer locking and mbcache coordination to avoid modifying a block while another inode reuses it. Quota accounting must match allocation, reuse, and release paths. Corrupt xattr headers or entries must reliably fail closed with filesystem error reporting.

## Test and Build Signals
Build requires `CONFIG_EXT2_FS_XATTR`; namespace coverage varies with ACL and security symbols. Runtime signals include creating, replacing, listing, sizing, and deleting user/trusted/security xattrs; sharing identical xattr blocks across files; freeing xattr blocks on inode deletion; handling synchronous inodes; and rejecting malformed xattr blocks with ext2 errors.
