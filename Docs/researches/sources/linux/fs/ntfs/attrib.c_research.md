# Research: sources/linux/fs/ntfs/attrib.c

## Purpose
`attrib.c` is the central NTFS attribute implementation for this driver. It resolves attributes inside MFT records and attribute lists, maps non-resident runlists from mapping pairs, creates/removes/moves attribute records, converts attributes between resident and non-resident forms, updates mapping pairs after allocation changes, and implements resize/range operations used by truncation, fallocate, hole punching, insertion, collapse, and attribute reads.

## Important APIs/data structures
- `AT_UNNAMED` is the shared unnamed-attribute sentinel used by lookup/open paths.
- `struct ntfs_attr_search_ctx` is the main cursor for walking attributes; it tracks the current MFT record, attribute record, attribute-list entry, mapped base record, and extent record state.
- Runlist-facing APIs include `ntfs_map_runlist_nolock`, `ntfs_map_runlist`, `ntfs_attr_vcn_to_lcn_nolock`, `ntfs_attr_find_vcn_nolock`, `__ntfs_attr_find_vcn_nolock`, `ntfs_attr_map_whole_runlist`, `ntfs_attr_vcn_to_rl`, and `ntfs_attr_map_cluster`.
- Attribute lookup/lifetime APIs include `ntfs_attr_lookup`, `ntfs_attr_get_search_ctx`, `ntfs_attr_reinit_search_ctx`, `ntfs_attr_put_search_ctx`, `ntfs_attr_open`, and `ntfs_attr_close`.
- Record mutation APIs include `ntfs_attr_record_resize`, `ntfs_resident_attr_value_resize`, `ntfs_resident_attr_record_add`, `ntfs_attr_record_rm`, `ntfs_attr_record_move_to`, `ntfs_attr_record_move_away`, and `ntfs_attr_add`.
- Size/range APIs include `ntfs_attr_make_non_resident`, `ntfs_attr_set`, `ntfs_attr_set_initialized_size`, `ntfs_attr_update_mapping_pairs`, `__ntfs_attr_truncate_vfs`, `ntfs_attr_expand`, `ntfs_attr_truncate_i`, `ntfs_attr_truncate`, `ntfs_attr_rm`, `ntfs_attr_remove`, `ntfs_non_resident_attr_insert_range`, `ntfs_non_resident_attr_collapse_range`, `ntfs_non_resident_attr_punch_hole`, and `ntfs_attr_fallocate`.
- It operates directly on `struct ntfs_inode`, `struct ntfs_volume`, `struct mft_record`, `struct attr_record`, `struct attr_list_entry`, `struct runlist`, and `struct runlist_element`.

## Control flow
- Runlist mapping begins with an existing runlist hole or `LCN_RL_NOT_MAPPED`; `ntfs_map_runlist_nolock` finds the appropriate attribute extent, decompresses mapping pairs into `ni->runlist`, and restores any caller-supplied search context. Public wrappers take the runlist lock or retry VCN conversion after remapping.
- Lookup starts with `ntfs_attr_find` for a single MFT record. `ntfs_attr_lookup` delegates to `ntfs_external_attr_find` when the base inode has an attribute list, which walks list entries, maps extent MFT records as needed, validates instance/type/name consistency, and returns an insertion point on `-ENOENT`.
- Resident record resizing uses `ntfs_attr_record_resize` to move following attributes in the MFT record and update `bytes_in_use`; value resizing wraps this and clears newly exposed resident bytes.
- Resident-to-nonresident conversion allocates clusters, builds mapping pairs, rewrites the attribute record layout, fills in non-resident sizes/compression fields, initializes `ni->runlist`, and only then flips the in-memory nonresident flag. Error paths attempt to restore the resident record and free clusters.
- Adding an attribute first tries the base record, then existing extent records, then creates an attribute list or a new extent record. It chooses resident or non-resident layout based on `$AttrDef` constraints and record-space pressure.
- `ntfs_attr_update_mapping_pairs` is the major reconciliation loop: it walks all extents, adjusts sparse/compressed metadata, resizes mapping-pair storage, writes mapping pairs, marks obsolete extents with a delete marker, and allocates new extent records when the current record cannot hold all pairs.
- Truncate/expand paths branch by resident/nonresident and grow/shrink. Nonresident grow can append sparse holes or real clusters, then updates mapping pairs; shrink frees clusters, truncates the runlist, updates sizes, and may make an empty nonencrypted/noncompressed attribute resident.
- Range operations mutate runlists with insert/collapse/punch helpers, update allocation/data/initialized sizes, rewrite mapping pairs, and free removed physical clusters.
- `ntfs_attr_fallocate` first extends logical size if needed, optionally restores the original data size for keep-size mode, then allocates/zeros initialized holes and finally flushes delayed mapping-pair updates.

## Dependencies
- Local NTFS modules: `attrib.h`, `attrlist.h`, `lcnalloc.h`, `debug.h`, `mft.h`, `ntfs.h`, and `iomap.h`.
- Kernel facilities: writeback/page-cache helpers, folios, `iomap_dirty_folio`, locks, endianness helpers, error-pointer conventions, and VFS inode/page state.
- External NTFS helpers referenced here include mapping-pair build/decompress/size helpers, runlist merge/truncate/range helpers, cluster allocation/free helpers, MFT record map/unmap/alloc/free helpers, inode open/close/extent attach helpers, Unicode/name collation helpers, and direct I/O zeroing.

## Integration points
- File read/write and mmap paths rely on its VCN-to-LCN and cluster allocation helpers to turn logical offsets into physical storage.
- `attrlist.c` uses `ntfs_attr_truncate_i`, `ntfs_inode_attr_pwrite`, and lookup contexts to persist `$ATTRIBUTE_LIST` changes.
- `compress.c` calls `ntfs_map_runlist`, `ntfs_attr_expand`, `ntfs_non_resident_attr_punch_hole`, and `ntfs_attr_update_mapping_pairs` for compressed I/O.
- Bitmap and allocator code are coupled through cluster allocation/free, sparse-run detection, compressed-size calculation, and volume free-space accounting.
- MFT/inode code integrates through attribute opening, closing, attribute-list creation, extent attachment, dirty MFT marking, and file-name dirty propagation for index updates.

## Risks
- Search-context restoration around mapped extent records is fragile; callers must not cache `ctx->attr` or `ctx->mrec` across remapping without refreshing them.
- Several metadata changes are multi-step and partially rollback-capable only; failures after cluster allocation or mapping-pair updates can leave leaked clusters or inconsistent metadata, often logged as requiring chkdsk.
- Attribute-list updates can move records and invalidate offsets, so code that calculates record offsets before list mutation must re-lookup.
- Sparse/compressed transitions add or remove the `compressed_size` field by shifting record layout, which is sensitive to free MFT record space and correct alignment.
- Some functions return mixed conventions (`-errno`, `-1`, special negative LCN values), increasing caller error-handling risk.
- Unsupported encrypted/compressed truncation cases return early; users of generic resize APIs need to preserve those constraints.

## Test/build signals
- This file is kernel C and depends on successful compilation against the NTFS driver headers and Linux folio/block/VFS APIs.
- Useful tests would cover resident resize, resident-to-nonresident conversion rollback, attribute-list extent lookup, full runlist mapping across extents, sparse expansion, cluster allocation rollback, hole punch/collapse/insert, and fallocate keep-size behavior.
- Static signals to watch are lock ordering around `mrec_lock` and `runlist.lock`, endian conversions in on-disk records, bounds checks for MFT record layout, and any compiler warnings around pointer arithmetic or mismatched error returns.
