# Research: sources/linux/fs/ntfs/index.h

## Purpose

`index.h` defines the NTFS index context and exported index-management API. It is the contract between directory/name handling, inode metadata synchronization, and the generic index B-tree implementation in `index.c`.

## Important APIs/data structures

- `VCN_INDEX_ROOT_PARENT` is the sentinel parent VCN for entries rooted in resident `$INDEX_ROOT`.
- `MAX_PARENT_VCN` bounds the stored traversal path depth.
- `struct ntfs_index_context` records the index inode, index name, current entry, entry data, resident or allocation-backed location, attribute search context, index block buffer, allocation inode, parent entry positions, parent VCNs, dirty/sync-write state, block size, and VCN size.
- `ntfs_index_entry_inconsistent()` validates index entries.
- `ntfs_index_ctx_get()`, `ntfs_index_ctx_put()`, and `ntfs_index_ctx_reinit()` manage context lifecycle.
- `ntfs_index_lookup()`, `ntfs_index_walk_down()`, and `ntfs_index_next()` support search and ordered iteration.
- `ntfs_index_entry_mark_dirty()`, `ntfs_icx_ib_sync_write()`, `ntfs_ie_add()`, `ntfs_index_add_filename()`, `ntfs_index_rm()`, and `ntfs_index_remove()` support mutation.
- `ntfs_ia_open()` opens the `$INDEX_ALLOCATION` fake inode backing large indexes.

## Control flow

The header has no executable control flow, but its context fields encode the control flow of index operations: a caller obtains a context, lookup or traversal positions `entry` and location fields, mutation marks root or allocation blocks dirty, and context release writes dirty allocation blocks and releases search contexts/fake inodes.

## Dependencies

The header includes Linux `fs.h`, NTFS attribute definitions, and MFT definitions. It depends on NTFS layout structures for index root/block/entry types and on `struct ntfs_inode`, `struct ntfs_volume`, and `struct ntfs_attr_search_ctx` declarations provided through included NTFS headers.

## Integration points

Directory iteration and lookup use traversal/search APIs for `$I30`. Inode writeback uses lookup and dirty APIs to update parent directory filename index records. Directory modification paths use add/remove APIs. Any caller that modifies `ictx->entry` must use the dirty/write functions before releasing the context.

## Risks

The context exposes many internal pointers directly, including pointers into mapped MFT records and heap index-block buffers. Callers must not retain `entry` or `data` beyond context lifetime or after reinitialization. `MAX_PARENT_VCN` limits index depth; unexpectedly deep or corrupt indexes fail. Dirty writes are tied to context release or explicit sync, so forgetting to mark dirty or incorrectly setting `is_in_root` can lose metadata updates.

## Test/build signals

Build signals are clean compilation of all index users with this API. Runtime signals include context lifecycle tests around lookup, iteration, add/remove, dirty marking, synchronous index block writes, and failure paths where contexts must release attribute search contexts and fake inodes without leaks.
