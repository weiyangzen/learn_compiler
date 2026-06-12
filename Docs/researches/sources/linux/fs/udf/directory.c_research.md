# Research: sources/linux/fs/udf/directory.c

## Purpose
`directory.c` provides the low-level iterator and writer for UDF file identifier descriptors. It reads directory entries from inline-in-ICB data or block-backed extents, verifies descriptor integrity, handles entries that cross block boundaries, performs directory readahead, writes updated descriptors with CRCs, appends directory blocks, and parses short/long allocation descriptors.

## Important APIs/Data Structures
- Iterator APIs: `udf_fiiter_init`, `udf_fiiter_advance`, `udf_fiiter_release`, `udf_fiiter_write_fi`, `udf_fiiter_update_elen`, and `udf_fiiter_append_blk`.
- Descriptor parsers: `udf_get_fileshortad` and `udf_get_filelongad`.
- Internal helpers: `udf_verify_fi`, `udf_copy_fi`, `udf_readahead_dir`, `udf_fiiter_bread_blk`, `udf_fiiter_advance_blk`, `udf_fiiter_load_bhs`, buffer-copy helpers, and CRC helpers.
- Data structures: `struct udf_fileident_iter`, `struct fileIdentDesc`, `struct udf_inode_info`, `struct extent_position`, `struct kernel_lb_addr`, `struct short_ad`, and `struct long_ad`.

## Control Flow
Iterator initialization sets up state, allocates a no-fail name buffer, and either copies an inline entry from `i_data` or maps the starting directory block with `inode_bmap`. Block-backed iteration loads one or two buffers depending on whether the descriptor or filename crosses a block boundary. `udf_copy_fi` copies the descriptor, verifies tag identity, impUse alignment, size bounds, EOF bounds, and CRC-length agreement, then points `iter->name` either into the source buffer or into `namebuf` for split names.

Advancing adds the current entry length to `iter->pos`, releases consumed buffers, advances extents as needed, loads more buffers, and copies/verifies the next descriptor. Writing reconstructs the file identifier descriptor and optional impUse/name data across one or two buffers, recalculates CRC and tag checksum, dirties buffers or inode data, and increments the directory i_version. Appending a block rounds the last extent, allocates/maps a new directory block with `udf_bread`, refreshes extent mapping, and installs the new buffer into the iterator.

## Dependencies
The file depends on `udfdecl.h`, `udf_i.h`, VFS buffer-head APIs, block I/O readahead, CRC-ITU-T, inode versioning, UDF block mapping, extent iteration, directory entry length helpers, tag checksum/update helpers, and metadata dirty tracking.

## Integration Points
- `dir.c` uses the iterator for readdir.
- Directory mutation code outside this work item uses the write/update/append helpers to create, delete, or alter FIDs.
- `inode.c` supplies `inode_bmap`, `udf_bread`, `udf_next_aext`, and extent mutation support.
- `ecma_167.h` defines `struct fileIdentDesc`, extent descriptor layouts, and descriptor tag constants.

## Risks
- Directory entries can straddle blocks; mistakes in two-buffer copying or CRC calculation corrupt directory contents.
- `udf_verify_fi` rejects entries larger than one block even though long impUse fields may be spec-allowed; that is an explicit unsupported-media boundary.
- The iterator uses `GFP_KERNEL | __GFP_NOFAIL` because verified-directory mutation cannot easily roll back allocation failures.
- Extent advancement treats non-recorded directory extents before EOF as corruption.
- `udf_fiiter_append_blk` must roll back rounded extent length if block allocation fails.

## Test/Build Signals
- Tests should cover inline directories, short and long allocation descriptors, entries split across blocks, invalid tag IDs, unaligned impUse, CRC-length mismatch, directory EOF boundaries, readahead, and appending a directory block.
- Build signals require CRC support, buffer-head support, and successful linkage with inode extent helpers.
