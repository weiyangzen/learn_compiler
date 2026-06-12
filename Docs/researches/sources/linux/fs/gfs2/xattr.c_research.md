# Research: sources/linux/fs/gfs2/xattr.c

## Purpose
`xattr.c` implements GFS2 extended attribute lookup, listing, get/set/remove, stuffed and unstuffed value storage, indirect xattr block management, ACL xattr retrieval, and xattr fork deallocation.

## Important APIs/data structures
Local structures include `struct ea_find`, `struct ea_list`, and `struct ea_set`. Public functions are `gfs2_listxattr`, `gfs2_xattr_acl_get`, `__gfs2_xattr_set`, `gfs2_ea_dealloc`, and xattr handler arrays `gfs2_xattr_handlers_max` and `gfs2_xattr_handlers_min`. The header-defined `struct gfs2_ea_request` and `struct gfs2_ea_location` describe requested writes and found records.

## Control flow
Iteration starts with `ea_foreach`, reading `ip->i_eattr` as either a direct EA block or an indirect block of EA block pointers, then validating each EA record in `ea_foreach_i`. Lookup uses `gfs2_ea_find`; get paths copy stuffed data directly or read unstuffed data blocks with `gfs2_iter_unstuffed`. Listing prefixes names based on EA type.

Set paths validate immutability, name length, size, and create/replace flags. New xattr forks use `ea_init`; existing forks first try to reuse or split a free record with `ea_set_simple`, and otherwise append a block or convert to an indirect block through `ea_set_block`. Unstuffed writes allocate ED blocks and store block pointers in the EA header. Remove paths merge record lengths or mark records unused, and free unstuffed data under rgrp/quota/transaction control. Deallocation frees all unstuffed values, indirect blocks, and finally the primary EA block.

## Dependencies
The file depends on GFS2 glocks, metadata I/O, quota, rgrp allocation, transactions, statfs updates, dinode serialization, and on-disk EA formats. It also integrates with Linux xattr handlers, POSIX ACL xattr access, capabilities for trusted xattrs, and user buffer length semantics.

## Integration points
VFS xattr operations use `gfs2_xattr_get` and `gfs2_xattr_set` through handler tables selected by superblock format. ACL code uses `gfs2_xattr_acl_get`. Inode eviction calls `gfs2_ea_dealloc` to remove xattr forks before freeing dinodes. Allocation and deallocation feed rgrp, quota, statfs, and revoke paths.

## Risks
EA record walking must reject zero-length, out-of-buffer, and unsupported-type records to avoid corrupt metadata traversal. Stuffed-to-unstuffed replacement can require two phases; failure handling must avoid leaking newly allocated blocks or prematurely removing old unstuffed data. Indirect xattr block deallocation spans multiple rgrps and requires correct rgrp list locking. The snapshot contains duplicated returns/labels and a duplicated error return in `gfs2_xattr_get`, so build and control-flow review are required.

## Test/build signals
Build should catch duplicated labels such as repeated `out:` in `ea_set_block`. Runtime tests should cover `listxattr`, get/set/remove for user/security/trusted xattrs, ACL retrieval, create/replace flags, stuffed and unstuffed values, direct-to-indirect conversion, xattr fork deallocation during inode eviction, quota/statfs changes, and corruption handling for malformed EA records.
