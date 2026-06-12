# Research: sources/linux/fs/ext4/inline.c

## Purpose

`inline.c` implements ext4 inline data support: storing small regular-file data, symlink targets, and compact directory entries inside the inode body and its in-inode xattr area instead of allocating external data blocks. It manages discovery, creation, growth, reads, writes, directory operations, truncation, iomap reporting, and conversion from inline storage to normal extent/block storage when inline capacity is exceeded.

The storage model is split between `raw_inode->i_block` (`EXT4_MIN_INLINE_DATA_SIZE`, equal to the inode block array size) and a system xattr named `system.data`. Directories use a special inline layout where only the parent inode number for `..` is stored at the beginning, while `.` and `..` are synthesized for lookup/readdir consumers.

## Important APIs and Data Structures

- `EXT4_XATTR_SYSTEM_DATA`, `EXT4_MIN_INLINE_DATA_SIZE`, `EXT4_INLINE_DOTDOT_OFFSET`, and `EXT4_INLINE_DOTDOT_SIZE` define the inline xattr name and inline directory layout constants.
- `EXT4_I(inode)->i_inline_off` stores the offset of the inline xattr entry inside the raw inode; `i_inline_size` stores total inline payload capacity including `i_block`.
- `struct ext4_iloc` carries the inode-table buffer and raw inode position; almost every operation calls `ext4_get_inode_loc()` and releases `iloc.bh`.
- `struct ext4_xattr_ibody_find` and `struct ext4_xattr_info` are used to find, create, resize, and delete the `system.data` xattr.
- `ext4_get_max_inline_size()` computes how much inline capacity currently exists by inspecting in-inode xattr free space.
- `ext4_find_inline_data_nolock()` discovers an existing inline xattr during inode load and initializes `i_inline_off`/`i_inline_size`.
- `ext4_read_inline_data()` and `ext4_write_inline_data()` copy payload between the inode body/xattr area and caller buffers.
- `ext4_try_to_write_inline_data()`, `ext4_generic_write_inline_data()`, and `ext4_write_inline_data_end()` integrate inline regular-file writes with the buffered write path.
- Directory APIs include `ext4_try_create_inline_dir()`, `ext4_try_add_inline_entry()`, `ext4_find_inline_entry()`, `ext4_delete_inline_entry()`, `ext4_read_inline_dir()`, `ext4_inlinedir_to_tree()`, and `empty_inline_dir()`.
- Conversion APIs include `ext4_destroy_inline_data()`, `ext4_convert_inline_data()`, `ext4_inline_data_truncate()`, and internal helpers that materialize inline contents into the first data block.
- `ext4_inline_data_iomap()` exposes inline bytes as `IOMAP_INLINE` for fiemap/iomap reporting.

## Control Flow

Inline discovery starts in `ext4_find_inline_data_nolock()`: it reads the inode, looks up the `system.data` xattr, rejects external xattr inode references, and records offset and total size. Capacity checks flow through `ext4_get_max_inline_size()`, which reads the inode and asks `get_max_inline_xattr_value_size()` how much xattr value space is available after existing in-inode xattrs.

Inline creation and growth are centralized in `ext4_prepare_inline_data()`. It first checks `EXT4_STATE_MAY_INLINE_DATA`, verifies maximum size, takes the xattr write lock, refreshes inline metadata, then either calls `ext4_create_inline_data()` or `ext4_update_inline_data()`. Creation adds the `system.data` xattr, zeros the `i_block` payload area, clears `EXT4_INODE_EXTENTS`, sets `EXT4_INODE_INLINE_DATA`, and dirties the inode location through the journal. Growth resizes the xattr value while preserving the old bytes.

Regular-file reads go through `ext4_readpage_inline()`. It holds `xattr_sem` for reading, verifies inline data still exists, reads only folio index 0 through `ext4_read_inline_folio()`, zero-fills the rest of the folio, marks it uptodate, and unlocks it. Nonzero folio indexes are zeroed and marked uptodate because inline data can only occupy the first page.

Regular-file writes first try inline storage in `ext4_try_to_write_inline_data()` or delayed-allocation mode via `ext4_generic_write_inline_data(..., da=true)`. If `pos + len` fits, the code starts a journal transaction, prepares inline data, locks folio 0, reads existing inline contents if needed, grants journal write access to the inode buffer, and returns with the folio locked for the write path. `ext4_write_inline_data_end()` copies the bytes back into the inline inode/xattr storage, marks the folio uptodate but not dirty, updates `i_size`, marks the inode dirty, and handles failed extension cleanup through the orphan/truncate path.

If inline capacity is exceeded, conversion diverges by mode. Non-delalloc conversion uses `ext4_convert_inline_data_to_extent()`: start a transaction, lock folio 0, read inline bytes into page cache, destroy inline metadata, allocate block mappings with `ext4_block_write_begin()`, optionally journal data buffers, and commit the write. Delalloc conversion uses `ext4_da_convert_inline_data_to_extent()`: read inline bytes into folio 0, prepare delayed block mappings with `ext4_da_get_block_prep`, mark the folio dirty/uptodate, clear `EXT4_STATE_MAY_INLINE_DATA`, and leave writeback to finish materialization.

Inline directories have separate control flow. `ext4_try_create_inline_dir()` initializes inline data with a parent inode number and empty dirent space. `ext4_try_add_inline_entry()` first tries the inode-body inline space after the stored `..` value, then grows into xattr value space with `ext4_update_inline_dir()`, and finally calls `ext4_convert_inline_data_nolock()` when no inline room remains. Conversion validates all inline dirents, destroys inline metadata, allocates logical block 0, and initializes a normal directory block. Lookup/search reads both inline regions, while readdir and htree conversion synthesize `.` and `..` before iterating the stored entries.

Truncation through `ext4_inline_data_truncate()` starts a transaction, adds the inode to the orphan list, shrinks the xattr value if the new size falls below old inline size, zeroes trailing bytes in `i_block`, updates `i_inline_size` and `i_disksize`, marks times and the inode dirty, and removes the orphan record for linked inodes. `ext4_convert_inline_data()` is the explicit external conversion path used by mmap/page-fault and setattr callers.

## Dependencies

This file depends on ext4 journaling (`ext4_journal_start()`, `ext4_journal_get_write_access()`, `ext4_mark_iloc_dirty()`, `ext4_handle_dirty_metadata()`), xattr internals (`ext4_xattr_ibody_find()`, `ext4_xattr_ibody_set()`, `ext4_xattr_ibody_get()`), extent/block mapping (`ext4_map_blocks()`, `ext4_ext_tree_init()`, `ext4_block_write_begin()`), directory helpers (`ext4_find_dest_de()`, `ext4_insert_dentry()`, `ext4_search_dir()`, `ext4_check_dir_entry()`), page-cache folio APIs, iomap reporting, fscrypt name/hash support through directory helpers, and ext4 inode state/flag helpers from `ext4.h`.

Locking depends heavily on `EXT4_I(inode)->xattr_sem` and the xattr write-lock wrappers, plus `i_data_sem` during destructive layout changes. Journal handles must be active before modifying raw inode bytes or xattr entries.

## Integration Points

- `inode.c` calls inline write helpers from `ext4_write_begin()`, `ext4_da_write_begin()`, `ext4_write_end()`, `ext4_da_write_end()`, `ext4_truncate()`, `ext4_page_mkwrite()`, and inode load paths.
- Directory code calls inline create/add/find/delete/read helpers to keep small directories resident in the inode.
- Fiemap/iomap reporting uses `ext4_inline_data_iomap()` via `ext4_iomap_begin_report()`.
- Symlink handling can call `ext4_read_inline_link()` for inline symlink targets.
- Conversion paths hand off to normal ext4 block/extent code once inline storage is no longer viable.

## Risks

- Inline data and extents flags must remain mutually exclusive; missed flag updates can make inode interpretation ambiguous.
- Corrupt xattr entries, bad offsets, or external xattr inode references for `system.data` are treated as filesystem corruption and must not be ignored.
- Conversion failure is high risk because bytes are moved from raw inode/xattr storage into page cache or a new data block. The restore path logs emergency data-loss warnings if inline metadata cannot be recreated.
- Directory inline offsets are nonstandard because `.` and `..` are synthesized; bugs in cookie translation or rec_len handling can break readdir persistence.
- Lock ordering across folio locks, `xattr_sem`, `i_data_sem`, and journal handles is delicate. Several paths intentionally avoid marking inode dirty under folio lock.
- Delalloc conversion clears `EXT4_STATE_MAY_INLINE_DATA` before actual writeback finishes; callers must flush if they need conversion completion.
- `ext4_read_inline_folio()` treats inline size above `PAGE_SIZE` as corruption, protecting folio writes from overflow.

## Test and Build Signals

- Build coverage requires `fs/ext4/inline.o` through the ext4 filesystem configuration.
- Relevant runtime coverage includes creating small files, growing them past inline capacity, shrinking them, mmap writes to inline files, inline symlink reads, and directory operations that add/delete entries until conversion to block-backed directories.
- xfstests-style signals should include inline-data mount/feature configurations, fsck after crash/replay scenarios, and ENOSPC conversion cases.
- KUnit coverage in the listed subset is indirect; `inode-test.c` verifies timestamp decoding only, not inline data.
- Important failure signals include `-EFSCORRUPTED`, `-ENOSPC`, `-EIO`, orphan-list cleanup paths, and emergency log messages during failed restore after conversion.
