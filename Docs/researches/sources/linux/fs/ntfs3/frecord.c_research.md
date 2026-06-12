# Research: sources/linux/fs/ntfs3/frecord.c

## Purpose

`frecord.c` manages NTFS file-record state for a loaded `struct ntfs_inode`. Its responsibilities include locating and loading base/extension MFT records, enumerating and inserting/removing attributes, creating and shrinking attribute lists, freeing all file resources during deletion, managing file-name attributes and parent-directory indexes, reading/writing compressed frames, handling WOF external compression, updating duplicated parent metadata, and writing dirty MFT records.

This file is the main glue between high-level inode operations and low-level NTFS on-disk records. It maintains the relationship between an inode's base MFT record, child MFT records in `ni->mi_tree`, `ATTR_LIST` entries, runlists, directory indexes, and per-file cached metadata.

## Important APIs/Data Structures

- `ni->mi` is the primary `struct mft_inode`; `ni->mi_tree` is an rbtree of extension records keyed by record number.
- `ni->attr_list` stores the in-memory attribute-list entries, list runlist, size, and dirty flag.
- `struct ATTRIB` and `struct ATTR_LIST_ENTRY` are the core on-disk attribute descriptors manipulated throughout the file.
- `struct runs_tree` describes nonresident mappings for file data, attribute lists, WOF data, and compression frames.
- Public helpers include `ni_find_attr`, `ni_enum_attr_ex`, `ni_insert_nonresident`, `ni_insert_resident`, `ni_remove_attr`, `ni_delete_all`, `ni_fname_name`, `ni_fname_type`, `ni_new_attr_flags`, `ni_parse_reparse`, `ni_read_folio_cmpr`, `ni_read_frame`, `ni_write_frame`, `ni_remove_name`, `ni_add_name`, `ni_rename`, `ni_is_dirty`, `ni_seek_data_or_hole`, `ni_write_parents`, `ni_write_inode`, and delayed-allocation allocation helpers.
- Under `CONFIG_NTFS3_LZX_XPRESS`, `ni_decompress_file` and `decompress_lzx_xpress` support external WOF-compressed data.

## Control Flow

MFT-record lookup begins with `ni_find_mi`, `ni_load_mi_ex`, and `ni_load_mi`. Already-loaded extension records are found in `ni->mi_tree`; missing records are read with `mi_get` and attached. Attribute lookup uses the primary record directly when no attribute list is present or for mandatory primary attributes, otherwise it finds a matching list entry, loads the referenced MFT record, and validates that the located attribute covers the requested VCN.

Attribute insertion starts with `ni_insert_attr`. If the primary record has space, it inserts there. Otherwise `ni_ins_attr_ext` ensures an attribute list exists, searches loaded child records for a compatible target, or allocates a new child MFT record. Special handling keeps `$MFT::$DATA`'s first segment in the base record by evicting other attributes first. `ni_create_attr_list`, `ni_expand_list`, and `ni_expand_mft_list` create and grow attribute lists when records overflow; `ni_try_remove_attr_list` later attempts to repack everything back into the base record when possible.

Attribute removal and deletion flow through `ni_remove_attr`, `ni_remove_attr_le`, and `ni_delete_all`. `ni_delete_all` enumerates all attributes, removes object-id/reparse indexes when needed, deallocates all nonresident runs, destroys the attribute list, frees child MFT records, clears the base record in-use flag, writes dirty records, and returns all records to the MFT bitmap.

Name management keeps MFT `ATTR_NAME` attributes and directory index entries consistent. `ni_add_name` validates Windows naming rules, optionally hides dot files, fills duplicate metadata, inserts a resident name attribute, and inserts a directory entry. `ni_remove_name` deletes the directory entry and matching MFT name, optionally removing a paired DOS/Win32 name; it records enough state for `ni_remove_name_undo`. `ni_rename` prefers add-new then remove-old so an allocation failure does not leave the file nameless.

Compressed reads use `ni_read_folio_cmpr` to lock or allocate all pages in a compression frame, then call `ni_read_frame`. `ni_read_frame` maps the page array with `vmap`, handles resident data, zeros beyond valid size, dispatches WOF LZX/XPRESS or native LZNT decompression, reads compressed on-disk bytes through runlists, and marks pages uptodate. Native compressed writes use `ni_write_frame`, which compresses a frame with LZNT, allocates/sparsifies the frame through `attr_allocate_frame`, and writes either compressed bytes or the original frame.

External compressed files are parsed by `ni_parse_reparse`; writable opens can call `ni_decompress_file`, which allocates normal data clusters, reads/decompresses each WOF frame into the main data stream, removes `WofCompressedData` and `ATTR_REPARSE`, deallocates old compressed runs, clears sparse/reparse flags, and switches the mapping back to normal NTFS aops.

Inode writeback is coordinated by `ni_write_inode`. It updates standard-info timestamps and file attributes, updates duplicated metadata in all parent directory entries with `ni_update_parent`, writes or removes attribute lists, writes dirty extension records, frees empty child records, and writes the base MFT record. If a parent directory cannot be locked, it sets `NI_FLAG_UPDATE_PARENT` and re-dirties the inode.

## Dependencies

The file depends on lower NTFS3 layers for MFT record I/O (`mi_get`, `mi_put`, `mi_write`, `mi_insert_attr`, `mi_remove_attr`, `mi_pack_runs`, `mi_format_new`), attribute-list helpers (`al_add_le`, `al_remove_le`, `al_enumerate`, `al_update`, `al_destroy`), runlist helpers (`run_pack`, `run_unpack`, `run_deallocate`, `run_lookup_entry`, `run_add_entry`), allocation and attribute sizing helpers (`attr_set_size_ex`, `attr_data_get_block`, `attr_make_nonresident`, `attr_allocate_frame`, `attr_load_runs_*`), directory index helpers (`indx_insert_entry`, `indx_delete_entry`, `indx_update_dup`, `indx_clear`), and metadata index helpers for reparse/object-id records.

Kernel dependencies include rbtree management, inode/page/folio APIs, `vmap`/`vunmap`, `kvmalloc`, writeback/dirty inode APIs, and optional LZX/XPRESS decompression libraries.

## Integration Points

- `file.c` calls compressed frame, delayed allocation, seek-data/hole, parent sync, and decompression helpers from this file.
- Inode lifecycle code calls `ni_clear`, `ni_delete_all`, `ni_is_dirty`, and `ni_write_inode`.
- Directory operations use `ni_add_name`, `ni_remove_name`, and `ni_rename` to synchronize file-name attributes with index entries.
- Attribute and allocation layers call insertion/removal helpers to modify MFT records and attribute lists.
- Reparse and compression parsing feeds inode flags used by open/read/write/mmap restrictions.
- Fsync uses `ni_write_parents` to push parent directory metadata after a child update.

## Risks

- Attribute-list updates are high risk because list entries, attribute IDs, MFT references, child records, and copied attribute bodies must stay consistent through partial failures.
- Record-space calculations use on-disk sizes and offsets. A wrong alignment or bounds assumption can corrupt an MFT record.
- Moving `$MFT::$DATA` segments has bootstrapping constraints; invalid placement can make later MFT reads impossible.
- Compression frame handling maps several pages at once and must correctly handle sparse frames, incomplete frames, valid-size zeroing, resident data, and optional external compression support.
- `ni_decompress_file` transforms a file in-place across data allocation, frame decode, old-run deallocation, attribute removal, and flag cleanup; failures mark the inode bad.
- Parent duplicate metadata updates can fail to lock directories, creating deferred dirty state that must be retried later.
- Deletion paths free storage and MFT records; mistakes can leak clusters or free still-referenced data.

## Test/Build Signals

- Build signals include `CONFIG_NTFS3_FS` and optional `CONFIG_NTFS3_LZX_XPRESS`.
- Focused tests should cover creating many attributes/hard links to force attribute lists and extension records, then shrinking/removing them.
- File-name tests should cover add/remove/rename across directories, paired DOS/Win32 names, invalid Windows names, hidden dot-file option behavior, and undo after insertion failure.
- Compression tests should cover native compressed reads/writes, sparse compressed frames, WOF XPRESS/LZX reads, writable open decompression, and systems with unsupported cluster/frame sizes.
- Metadata consistency tests should exercise unlink/delete, object-id and reparse cleanup, parent duplicate metadata after chmod/truncate/write, delayed allocation materialization, and seek-data/hole results over sparse/resident/nonresident files.
