# Research: sources/linux/fs/udf/inode.c

## Purpose
`inode.c` is the main UDF inode and extent engine. It implements inode eviction, page-cache address-space operations, in-ICB file expansion, logical-to-physical block mapping, extent growth/splitting/merging/preallocation, file size changes, disk inode read/write, allocation descriptor traversal and mutation, and inode lookup.

## Important APIs/Data Structures
- Exported/public APIs include `udf_aops`, `udf_expand_file_adinicb`, `udf_get_block`, `udf_bread`, `udf_setsize`, `udf_update_extra_perms`, `udf_write_inode`, `__udf_iget`, `udf_setup_indirect_aext`, `__udf_add_aext`, `udf_add_aext`, `udf_write_aext`, `udf_next_aext`, `udf_current_aext`, `udf_delete_aext`, and `inode_bmap`.
- Internal mapping and extent helpers include `udf_map_rq`, `udf_map_block`, `inode_getblk`, `udf_do_extend_file`, `udf_do_extend_final_block`, `udf_extend_file`, `udf_split_extents`, `udf_prealloc_extents`, `udf_merge_extents`, and `udf_update_extents`.
- Inode lifecycle helpers include `udf_evict_inode`, `udf_read_inode`, `udf_update_inode`, `udf_sync_inode`, `udf_alloc_i_data`, and permission/time conversion helpers.
- Core data structures are `struct udf_inode_info`, `struct extent_position`, `struct kernel_lb_addr`, `struct kernel_long_ad`, `struct fileEntry`, `struct extendedFileEntry`, `struct allocExtDesc`, and VFS folios/buffer heads.

## Control Flow
For reads and writes, VFS address-space operations call `udf_get_block` through mpage/block helpers. Non-creating lookup maps extents via `inode_bmap` under the inode data semaphore. Creating lookup takes the write side of `i_data_sem`, discards inappropriate preallocation, clears the extent cache, and calls `inode_getblk`. `inode_getblk` scans extents until the requested logical block, handles beyond-EOF holes, allocates a new block if needed, splits the target extent, optionally preallocates, merges adjacent compatible extents, writes the updated descriptor list, returns the physical block, and marks/syncs the inode.

Size changes enter through `udf_setsize`. Growing an in-ICB file either updates inline length or expands it to normal extents; normal growth creates hole extents and rounds final-block lengths. Shrinking truncates page cache, clears extent cache, and truncates extents. In-ICB files are handled specially by address-space operations: read/write use the file-entry data area rather than block mapping, and `udf_expand_file_adinicb` migrates inline data into normal page-cache-backed blocks.

Disk inode read validates partition bounds, reads FE/EFE/USE descriptors, follows strategy-4096 indirect ICBs with a nesting limit, initializes UDF-private state, ownership, permissions, size, times, allocation data, VFS operation tables, and special-device state. Disk inode write reconstructs FE/EFE/USE descriptors, copies allocation and extended attribute data, sets timestamps, permissions, ICB flags/file type, CRCs, checksums, and optionally syncs the buffer.

## Dependencies
The file depends on UDF declarations and media structures, VFS inode/page-cache/writeback APIs, buffer-head helpers, CRC/tag helpers, UDF time conversion, superblock options, block allocator APIs, metadata buffer tracking, directory/file/symlink operation tables, and allocation descriptor parsers from `directory.c`.

## Integration Points
- `file.c` calls `udf_get_block`, `udf_expand_file_adinicb`, `udf_setsize`, and release/truncate helpers.
- `directory.c` calls `inode_bmap`, `udf_bread`, and allocation descriptor iteration/mutation.
- `balloc.c` calls extent mutation helpers for unallocated-space table management and supplies block allocation/freeing back to inode mapping.
- `ialloc.c` relies on `udf_update_extra_perms` and later writeback through this file.
- `ecma_167.h` defines the FE/EFE/FID/AED/extent structures this file reads and writes.

## Risks
- Extent mutation is complex and failure-sensitive. `udf_update_extents` notes that insert failures can corrupt the extent list or leak blocks, so error handling must remain conservative.
- In-ICB expansion must preserve data if writeback fails; this path manually restores inline data and allocation type.
- Indirect extent and ICB traversal have explicit limits (`UDF_MAX_INDIR_EXTS`, `UDF_MAX_ICB_NESTING`) to bound corrupted-media loops.
- Locking relies on `i_data_sem`, inode locks, folio locks, and metadata buffer tracking; wrong ordering can race truncate, writeback, or directory mutation.
- Disk descriptor length and allocation-offset checks prevent overflows; weakening them can let corrupt media drive out-of-bounds access.

## Test/Build Signals
- Tests should cover FE and EFE inodes, USE entries, inline files, expansion from inline to extent-backed storage, sparse growth, truncate shrink, direct I/O fallback, page writeback, mmap writes, short and long allocation descriptors, indirect extents, preallocation/discard, corrupted descriptor bounds, and strategy-4096 ICB chains.
- Build signals include successful linkage with file, directory, balloc, symlink, superblock, and metadata-buffer helpers under `CONFIG_UDF_FS`.
