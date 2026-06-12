# Research: sources/linux/fs/f2fs/inline.c

## Purpose

`inline.c` implements F2FS inline data and inline dentry support. Inline data stores small regular-file or symlink payloads inside the inode node page, while inline dentries store small directory entries inside the directory inode. The file handles eligibility checks, read/write, truncation, conversion to regular blocks, recovery, lookup, insertion, deletion, readdir, empty-directory checks, and fiemap reporting for inline content.

## Important APIs and Data Structures

- Inline data APIs include `f2fs_may_inline_data`, `f2fs_sanity_check_inline_data`, `f2fs_do_read_inline_data`, `f2fs_truncate_inline_inode`, `f2fs_read_inline_data`, `f2fs_convert_inline_folio`, `f2fs_convert_inline_inode`, `f2fs_write_inline_data`, and `f2fs_recover_inline_data`.
- Inline dentry APIs include `f2fs_may_inline_dentry`, `f2fs_find_in_inline_dir`, `f2fs_make_empty_inline_dir`, `f2fs_try_convert_inline_dir`, `f2fs_add_inline_entry`, `f2fs_delete_inline_entry`, `f2fs_empty_inline_dir`, and `f2fs_read_inline_dir`.
- `f2fs_inline_data_fiemap` reports inline extents to FIEMAP callers.
- Important structures include inode node folios, `struct dnode_of_data`, `struct f2fs_dentry_ptr`, `struct f2fs_dir_entry`, `struct f2fs_filename`, `struct f2fs_io_info`, and `struct fiemap_extent_info`.
- Inline storage is addressed through `inline_data_addr`, sized by `MAX_INLINE_DATA(inode)`, and represented by inode flags such as `FI_INLINE_DATA`, `FI_INLINE_DENTRY`, and `FI_DATA_EXIST`.

## Control Flow

- Inline-data eligibility rejects atomic-write files, non-regular/non-symlink modes, files larger than inline capacity, and post-read-required files. Sanity checks reject inodes that have both inline data and block addresses or node IDs.
- Inline reads fetch the inode folio, verify that inline data still exists, copy inline bytes into data folio index 0, zero the rest, mark uptodate, and unlock the requested folio.
- Inline writes fetch the inode folio, wait for node writeback, copy data from the page-cache folio into inline storage, dirty the inode folio, clear the page-cache dirty tag, and set append/data-exist flags.
- Conversion to block-backed data reserves block 0, verifies the reserved address is `NEW_ADDR`, copies inline data into a page-cache folio, performs out-of-place writeback, waits for completion, marks append-write recovery state, truncates inline storage, clears inline flags, and balances the filesystem.
- Inline recovery compares previous and next inline flags: it can copy inline data from a recovered node, clear old inline data and recover regular data blocks, truncate regular blocks and restore inline data, or leave regular block recovery to the caller.
- Inline directory lookup builds an inline `f2fs_dentry_ptr` and searches via normal dentry search helpers.
- Inline directory conversion either moves raw inline dentries into a block dentry page when `i_dir_level` is zero, or backs up inline dentries and reinserts them with hashing when rehashing is required. Failure restores inline data where possible.
- Inline entry insertion allocates child inode metadata when needed, updates the inline bitmap/dentry/name arrays, writes parent inode metadata, and returns `-EAGAIN` after successful conversion so the caller can retry in regular-directory form.
- Deletion clears bitmap slots, dirties the inode folio, updates parent times, and drops child links.
- FIEMAP calculates an inline byte address inside the inode node block if the node has a valid physical address, or reports delalloc/unknown for `NEW_ADDR`.

## Dependencies

- Internal F2FS headers: `f2fs.h` and `node.h`.
- Directory helpers provide `make_dentry_ptr_inline`, `make_dentry_ptr_block`, `f2fs_find_target_dentry`, `f2fs_do_make_empty_dir`, `f2fs_add_regular_entry`, `f2fs_update_dentry`, `f2fs_update_parent_metadata`, and `f2fs_fill_dentries`.
- Block and node helpers provide inode folio lookup, dnode setup, block reservation, node info lookup, data block truncation, out-of-place writes, inode update, and balance operations.
- Kernel subsystems include folios/page cache, FIEMAP, tracing, memory allocation, and inode/dentry primitives.

## Integration Points

- File write, mmap, setattr, truncate, and fallocate paths call inline conversion or truncation before operations that need regular blocks.
- Inode reading and sanity checking call inline helpers to validate and recover inline status.
- Directory lookup/insertion/deletion/readdir paths use inline dentry helpers until the directory outgrows inline capacity.
- Recovery code uses `f2fs_recover_inline_data` to reconcile checkpointed and roll-forward inline state.
- FIEMAP callers see inline data through `f2fs_inline_data_fiemap`.
- Statistics are updated through inline inode/directory counters when flags are set or cleared.

## Risks

- Inodes with both inline data and block mappings indicate corruption; conversion and sanity checks must catch this before normal I/O proceeds.
- Inline conversion spans page cache, node folios, block allocation, writeback, and recovery flags; partial failure can lose data if ordering changes.
- Inline dentry conversion must preserve names, hashes, bitmaps, and parent/child inode metadata; rehash conversion has a restore path that must remain correct.
- Waiting for node writeback before modifying inline storage is required to avoid races with checkpoint or recovery.
- Inline directory `i_inline_xattr_size` compatibility handling is subtle because older layouts reserved inline-dentry space even without inline xattrs.
- FIEMAP inline physical addresses depend on inode node block validity; invalid assumptions could expose misleading extents.

## Test and Build Signals

- Tests should cover small regular files, symlinks, inline data growth past capacity, truncation to zero and partial truncation, writeback/recovery after conversion, and rejection for encrypted/verity/compressed post-read-required cases.
- Directory tests should cover inline empty directory creation, lookup, insertion until capacity, conversion to regular dentry block, rehashed conversion, deletion, readdir, and empty-dir checks.
- Corruption tests should exercise inline flag with block mappings, bad `i_addr[0]`, failed block reservation, and recovery combinations of previous/next inline flags.
- FIEMAP tests should verify inline extent flags and fallback to `-EAGAIN` after conversion.
