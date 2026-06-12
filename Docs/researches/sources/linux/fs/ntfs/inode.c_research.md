# Research: sources/linux/fs/ntfs/inode.c

## Purpose

`inode.c` is the NTFS inode lifecycle and metadata core. It creates normal, attribute, index, and extent inodes; reads MFT records into VFS/NTFS inode state; initializes operation tables; loads `$MFT` during mount; manages attribute lists and extent MFT records; writes dirty inode metadata; frees clusters and inodes on eviction; and provides low-level attribute pread/pwrite helpers used by EA and index code.

## Important APIs/data structures

- `ntfs_iget()`, `ntfs_attr_iget()`, and `ntfs_index_iget()` obtain cached or newly read VFS inodes for normal files/directories, fake attribute inodes, and fake index allocation inodes.
- `ntfs_alloc_big_inode()`, `ntfs_free_big_inode()`, `ntfs_evict_big_inode()`, and `ntfs_drop_big_inode()` integrate NTFS inode allocation/eviction with the VFS.
- `__ntfs_init_inode()` and `ntfs_new_extent_inode()` initialize NTFS-specific inode state and lock classes.
- `ntfs_set_vfs_operations()` assigns file, directory, symlink, special, MFT, and address-space operations.
- `ntfs_read_inode_mount()` bootstraps `$MFT` at mount time before normal MFT mapping is available.
- `__ntfs_write_inode()` syncs standard information, filename indexes, mapping pairs, base MFT records, and extent records.
- `ntfs_inode_sync_filename()` updates parent directory `$I30` entries for file size, allocation size, flags, timestamps, and reparse tag.
- `ntfs_inode_attach_all_extents()`, `ntfs_inode_add_attrlist()`, `ntfs_inode_free_space()`, and `ntfs_inode_close()` manage attribute-list and extent-record state.
- `ntfs_inode_attr_pread()` and `ntfs_inode_attr_pwrite()` provide byte I/O against fake attribute inodes.
- `ntfs_get_locked_folio()` wraps page-cache lookup/read with readahead.

## Control flow

The iget family uses `iget5_locked()` with `ntfs_test_inode()` and `ntfs_init_locked_inode()` to distinguish normal inodes from fake attribute/index inodes sharing an MFT number. Fresh normal inodes call `ntfs_read_locked_inode()`, fake attribute inodes call `ntfs_read_locked_attr_inode()`, and fake index inodes call `ntfs_read_locked_index_inode()`.

`ntfs_read_locked_inode()` initializes uid/gid/mode defaults, maps the MFT record, validates it is in use and not an extent, loads `$STANDARD_INFORMATION`, optional `$ATTRIBUTE_LIST`, and WSL EAs, determines file type from the MFT flags and reparse state, then either loads directory `$INDEX_ROOT` metadata or unnamed `$DATA` metadata. It validates compression/encryption/sparse combinations, resident/nonresident sizes, index block sizes, VCN sizes, and special `$Extend` view-index files before installing VFS operations.

`ntfs_read_locked_attr_inode()` mirrors base inode ownership/times, looks up the named attribute in the base inode, validates flags and resident/nonresident layout, sets size/allocation/compression state, assigns `ntfs_aops`, and grabs the base inode. `ntfs_read_locked_index_inode()` similarly reads `$INDEX_ROOT`, optional `$INDEX_ALLOCATION`, validates the matching `$BITMAP`, and attaches the base inode.

Mount-time `$MFT` loading reads record zero directly from the block device, applies MST fixups, loads any attribute list specially, iterates all `$DATA` extents to build the MFT runlist, and then lets normal inode reading finish once enough mapping is known.

Writeback in `__ntfs_write_inode()` ignores fake attribute inodes, maps and locks the base MFT record, updates mapping pairs when runlists are dirty, syncs standard information and filename index entries, writes the base record, maps extent record LCNs, and writes dirty extents. Eviction deletes unlinked base inodes by freeing nonresident clusters, extent records, and the base MFT record; otherwise it commits dirty metadata then releases runlists, attribute lists, names, targets, folios, and base references.

Attribute pread/pwrite uses fake attribute inodes. Resident reads/writes copy directly from or into the mapped attribute value and keep page zero coherent. Nonresident reads use page-cache folios; nonresident writes enlarge the attribute if needed, then either dirty folios or synchronously submit bios based on the runlist.

## Dependencies

This file depends on nearly every NTFS subsystem in this subset and nearby headers: allocation and runlists, time conversion, index helpers, attribute lists, reparse handling, EA/ACL metadata, attribute manipulation, iomap, object IDs, MFT mapping/writing, MST fixups, page cache and folio APIs, block-device I/O, VFS inode/writeback operations, lockdep classes, and kernel memory allocation.

## Integration points

`dir.c` and `index.c` open fake index allocation inodes through `ntfs_index_iget()` and use `I30` metadata loaded here. `ea.c` opens fake `$EA` and `$EA_INFORMATION` attribute inodes with `ntfs_attr_iget()` and uses `ntfs_inode_attr_pread/pwrite()`. `file.c` relies on operation tables selected here and calls `ntfs_truncate_vfs()` and `ntfs_extend_initialized_size()`. Inode writeback updates directory indexes through `index.c`, and normal inode loading applies EA-derived WSL metadata through `ea.c`.

## Risks

This file carries high corruption and lifetime risk. MFT parsing must reject bad base/extent relationships, impossible attribute sizes, invalid resident/nonresident offsets, unsupported compression units, index blocks larger than a page, and inconsistent bitmap sizes. Fake inodes share inode numbers with base inodes and depend on precise `ntfs_test_inode()` matching. Attribute lists and extent inode arrays require careful rollback on allocation or movement failure. Writeback can deadlock if invoked during unmount or while holding parent locks, hence several special cases. Attribute pwrite synchronous bio construction depends on correct runlist mapping and cluster/page offset math. Several failure paths mark the volume dirty/error and may leave inconsistent metadata requiring chkdsk.

## Test/build signals

Build signals include successful compilation of normal, fake attribute, fake index, and mount-time MFT paths with all referenced operation tables and helpers. Runtime coverage should include mounting volumes with resident/nonresident files, compressed/sparse/encrypted metadata combinations, attribute lists and extent records, large directories with `$INDEX_ALLOCATION`, `$Extend` reparse/object-id view indexes, WSL EA metadata loading, `$MFT` multi-extent runlists, inode writeback with filename index synchronization, eviction of linked and unlinked inodes, attribute pread/pwrite for resident and nonresident attributes, and fault injection for allocation, I/O, mapping-pair, and MFT corruption errors.
