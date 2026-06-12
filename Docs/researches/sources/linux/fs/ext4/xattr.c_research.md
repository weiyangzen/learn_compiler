# Research: sources/linux/fs/ext4/xattr.c

## Purpose

This file implements ext4 extended attribute storage, lookup, listing, mutation, sharing, deletion, and large-value support. It handles the two primary xattr locations used by ext4: the inode body and one external xattr block referenced by `EXT4_I(inode)->i_file_acl`. When `ea_inode` is enabled, large xattr values can also be stored in separate EA inodes with reference counts, hashes, quotas, and cache entries.

## Important APIs/Data Structures

- Public entry points: `ext4_xattr_get`, `ext4_listxattr`, `ext4_xattr_set`, `ext4_xattr_set_handle`, `ext4_xattr_set_credits`, `ext4_xattr_delete_inode`, `ext4_expand_extra_isize_ea`, `ext4_get_inode_usage`, `ext4_xattr_create_cache`, and `ext4_xattr_destroy_cache`.
- In-inode helpers: `ext4_xattr_ibody_get`, `ext4_xattr_ibody_find`, and `ext4_xattr_ibody_set`.
- External-block helpers: `ext4_xattr_block_get`, `ext4_xattr_block_find`, `ext4_xattr_block_set`, `ext4_xattr_release_block`, cache insert/find helpers, checksum helpers, and hash/re-hash helpers.
- EA inode helpers: `ext4_xattr_inode_iget`, `ext4_xattr_inode_get`, `ext4_xattr_inode_lookup_create`, `ext4_xattr_inode_update_ref`, `ext4_xattr_inode_dec_ref_all`, and `ext4_evict_ea_inode`.
- The file uses `struct ext4_xattr_info` as the requested name/value operation, `struct ext4_xattr_search` as a location cursor, `struct ext4_xattr_ibody_find` and local block-find structures for search state, and `struct ext4_xattr_inode_array` for deferred `iput()` of large EA inodes during cleanup.
- `ext4_xattr_handler_map` maps on-disk xattr namespace indexes to VFS xattr handlers, and `ext4_xattr_handlers` exports the handlers to ext4 inode operations.

## Control Flow

Reads enter `ext4_xattr_get`, reject forced shutdown and overlong names, take `xattr_sem` for read, try the inode body first, then fall back to the external block. Both paths validate layout, locate the entry by namespace/name, range-check the value, and either copy inline bytes or call `ext4_xattr_inode_get` for external EA-inode values.

Listing enters `ext4_listxattr`, takes the read side of `xattr_sem`, lists visible in-inode entries, then block entries. `ext4_xattr_list_entries` consults the namespace handler through `ext4_xattr_prefix` so unsupported or unauthorized namespaces are hidden.

Mutation enters `ext4_xattr_set`, initializes quotas, computes journal credits, starts an ext4 journal transaction, and calls `ext4_xattr_set_handle`. The handle-level path takes the write xattr lock, reserves inode write access, searches inode and block locations, enforces `XATTR_CREATE`/`XATTR_REPLACE`, and chooses remove, in-inode update, block update, or EA-inode retry. On success it updates the xattr compat feature bit, inode ctime/version, inode metadata, sync state, and fast-commit ineligibility.

The packed-entry mutation is centralized in `ext4_xattr_set_entry`. It computes old/new storage sizes, verifies free space, pre-acquires old EA inode access before mutation, removes old inline value space, inserts/removes/moves name entries, stores inline or EA-inode references, and recalculates hashes. `ext4_xattr_block_set` wraps this with copy-on-write for shared blocks, mbcache reuse of identical blocks, block allocation, block checksum updates, refcount updates, and old-block release.

Deletion during inode eviction is handled by `ext4_xattr_delete_inode`, which decrements EA-inode refs from the inode body, releases any external xattr block, clears `i_file_acl`, and marks the inode dirty in the same transaction. `ext4_expand_extra_isize_ea` supports inode extra-isize growth by moving selected in-inode xattrs into the block and shifting remaining entries.

## Dependencies

This file depends heavily on ext4 core structures and journaling: `ext4.h`, `ext4_jbd2.h`, `acl.h`, buffer heads, `jbd2` handles, quota APIs, mbcache, folio/page IO indirectly through inode block helpers, and VFS xattr handlers. It also depends on mount/features bits such as metadata checksums, `ea_inode`, inline data, xattrs, and fast commit.

## Integration Points

- VFS xattr operations call through handlers declared in other ext4 xattr namespace files and exported from this file.
- Security initialization calls `ext4_xattr_set_handle` from `xattr_security.c` using an existing transaction.
- ACL support is integrated through `nop_posix_acl_access` and `nop_posix_acl_default` handler entries when POSIX ACL config is enabled.
- Inode lifecycle code calls `ext4_xattr_delete_inode` and `ext4_evict_ea_inode`; inode format growth calls `ext4_expand_extra_isize_ea`.
- Mbcache stores reusable shared xattr blocks and reusable EA inodes. Quota accounting is charged to the owning inode even when EA inodes are shared.

## Risks

- The packed on-disk layout is sensitive to offset, padding, and terminator arithmetic; corrupt or malicious images can exercise integer bounds and overlap checks.
- Shared xattr blocks require strict buffer locking and mbcache coordination so refcounts, reuse, and freeing do not race.
- EA-inode refcounts are stored through inode timestamp/version fields, so compatibility and corruption handling are non-obvious.
- Journal credit estimation must cover block cloning, quota updates, EA inode allocation/free, and refcount changes; underestimation fails operations with `-ENOSPC`.
- In-place mutation after the “no failures past this point” boundary in `ext4_xattr_set_entry` depends on all failure-prone work being completed beforehand.
- Checksum/hash compatibility includes a signed-name hash fallback for old filesystems, which can mask legacy behavior but is important for mount compatibility.

## Test/Build Signals

- Build coverage depends on ext4, POSIX ACL, security, metadata checksum, inline data, and EA-inode configuration combinations.
- Useful runtime signals include xfstests xattr/acl/security tests, quota tests, large xattr tests, shared xattr block reuse tests, corrupted xattr block images, fsck round trips, and forced ENOSPC/fault injection around journal credit paths.
- Regression risk should be checked with mount options enabling/disabling `user_xattr`, filesystems with and without `ea_inode`, and metadata checksum verification.
