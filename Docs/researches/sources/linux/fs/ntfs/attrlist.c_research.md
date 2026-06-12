# Research: sources/linux/fs/ntfs/attrlist.c

## Purpose
`attrlist.c` manages the NTFS `$ATTRIBUTE_LIST` attribute after in-memory attribute records are added, removed, or relocated. It determines whether an attribute list is still needed, persists the in-memory list to the attribute stream, inserts sorted list entries, and removes list entries.

## Important APIs/data structures
- `ntfs_attrlist_need(struct ntfs_inode *ni)` checks whether any attribute-list entry references an MFT record other than the base inode.
- `ntfs_attrlist_update(struct ntfs_inode *base_ni)` opens the `$ATTRIBUTE_LIST` attribute, resizes it, writes `base_ni->attr_list`, and marks attribute-list state dirty.
- `ntfs_attrlist_entry_add(struct ntfs_inode *ni, struct attr_record *attr)` builds and inserts a new `struct attr_list_entry`.
- `ntfs_attrlist_entry_rm(struct ntfs_attr_search_ctx *ctx)` removes `ctx->al_entry` from the base inode list.
- Core data structures are `struct ntfs_inode`, `struct attr_record`, `struct attr_list_entry`, `struct ntfs_attr_search_ctx`, and MFT references built with `MK_LE_MREF`.

## Control flow
- `ntfs_attrlist_need` walks `ni->attr_list` in entry-length increments and returns true when an entry's `mft_reference` points away from `ni->mft_no`.
- `ntfs_attrlist_update` opens the attribute-list stream via `ntfs_attr_iget`, truncates it to the current in-memory size, handles an `$MFT` low-space fallback by truncating to zero and retrying, writes the full list with `ntfs_inode_attr_pwrite`, and releases the VFS inode.
- `ntfs_attrlist_entry_add` maps the source MFT record to get the sequence number, computes aligned entry length, uses `ntfs_attr_lookup` to find the insertion position, copies old list segments around a zeroed new entry, swaps `ni->attr_list`, updates the persisted attribute list, and frees the old buffer on success.
- `ntfs_attrlist_entry_rm` allocates a smaller list, copies everything except the target entry, replaces `base_ni->attr_list`, and persists the change.

## Dependencies
- Includes `mft.h`, `attrib.h`, and `attrlist.h`.
- Depends on attribute open/truncate/write helpers (`ntfs_attr_iget`, `ntfs_attr_truncate_i`, `ntfs_attr_truncate`, `ntfs_inode_attr_pwrite`), MFT mapping (`map_mft_record`, `unmap_mft_record`), search contexts, VFS inode refcounting (`iput`), and memory allocation (`kvzalloc`, `kvfree`).

## Integration points
- Called by `attrib.c` whenever an attribute record is added, removed, moved, or mapping pairs force new extents.
- Keeps the base inode's in-memory `attr_list` synchronized with the `$ATTRIBUTE_LIST` attribute stream.
- Updates `NInoAttrListNonResident` when the list grows into nonresident form and marks `NInoAttrListDirty` after successful persistence.

## Risks
- Entry insertion relies on `ntfs_attr_lookup` returning an appropriate `ctx->al_entry`; malformed or stale list state can place entries incorrectly.
- Error rollback in `ntfs_attrlist_entry_add` restores `attr_list` pointer and size but relies on the newly allocated buffer being the only uncommitted state.
- `ntfs_attrlist_entry_rm` replaces and frees the old list before `ntfs_attrlist_update`; if persistence fails, in-memory state has already changed.
- Entry walking assumes valid aligned `length` fields; corruption can lead to invalid iteration unless earlier validators caught it.

## Test/build signals
- Build should catch prototype drift with `attrlist.h` and `attrib.c`.
- Tests should cover add/remove ordering, base-versus-extent references, nonresident attribute-list growth, `$MFT` ENOSPC retry behavior, and recovery when persistence fails.
