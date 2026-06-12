# Research: sources/linux/fs/gfs2/inode.h

## Purpose

`inode.h` declares GFS2 inode-facing APIs and inline helpers used by file, inode, glock, and glock-operation code. It provides predicates for inode format and data mode, block-count conversion helpers, inode identity helpers, lookup/create/delete declarations, permission and file operation declarations, and conditional file-operation selection for DLM versus local flock builds.

## Important APIs/Data Structures

- Page/address-space helpers:
  - `gfs2_release_folio()`
  - `gfs2_internal_read()`
  - `gfs2_set_aops()`
- Inline inode/data-mode predicates:
  - `gfs2_is_stuffed()` checks inline-file state by testing `i_height`.
  - `gfs2_is_jdata()` checks `GFS2_DIF_JDATA`.
  - `gfs2_is_ordered()` and `gfs2_is_writeback()` inspect mount data mode.
  - `gfs2_is_dir()` checks the inode mode.
- Block accounting helpers:
  - `gfs2_set_inode_blocks()`
  - `gfs2_get_inode_blocks()`
  - `gfs2_add_inode_blocks()`
- Identity and directory helpers:
  - `gfs2_check_inum()` compares disk address and formal inode number.
  - `gfs2_inum_out()` writes an inode number into a directory entry.
  - `gfs2_check_internal_file_size()` validates internal metadata inode size/alignment.
- Inode lookup and lifecycle:
  - `gfs2_setup_inode()`
  - `gfs2_inode_lookup()`
  - `gfs2_lookup_by_inum()`
  - `gfs2_dinode_dealloc()`
  - `gfs2_lookupi()`
  - `gfs2_lookup_meta()`
  - `gfs2_dinode_out()`
- VFS-facing declarations:
  - `gfs2_permission()`
  - `gfs2_open_common()`
  - `gfs2_seek_data()` and `gfs2_seek_hole()`
  - `gfs2_fileattr_get()`, `gfs2_fileattr_set()`, and `gfs2_set_inode_flags()`
- File operation exports:
  - `gfs2_file_fops_nolock` and `gfs2_dir_fops_nolock`
  - `gfs2_file_fops` and `gfs2_dir_fops` when DLM locking is enabled, otherwise macros alias them to the nolock variants.
  - `gfs2_localflocks()` reports whether VFS-local locking should be used.

## Control Flow

The header itself contains only inline helpers and declarations. The most relevant inline flow is:

- Stuffed and journaling predicates gate write, mmap, and fallocate behavior in `file.c`.
- Block-count helpers convert GFS2 filesystem blocks to VFS sector-based `i_blocks` units and assert against underflow when subtracting.
- `gfs2_check_internal_file_size()` validates size bounds and block alignment, then marks inode inconsistency and returns `-EIO` on failure.
- Conditional compilation selects clustered file operations or local locking variants depending on `CONFIG_GFS2_FS_LOCKING_DLM`.

## Dependencies

The header includes Linux VFS, buffer-head, and mm headers plus `util.h`. Within this subset it depends on `incore.h` types through declarations and inlines that use `struct gfs2_inode` and `struct gfs2_sbd`; consumers normally include `incore.h` as well.

## Integration Points

- `file.c` implements `gfs2_open_common()`, seek helpers, file attributes, inode flag mapping, and file operation tables declared here.
- `inode.c` implements inode lookup, creation, permission, getattr/setattr, seek, and inode operation installation.
- `glops.c` uses inline helpers such as `gfs2_is_stuffed()`, `gfs2_set_inode_blocks()`, and `gfs2_set_aops()` while refreshing dinodes and syncing/invalidation.
- `glock.c` uses inode lookup helpers for iopen delete verification.

## Risks

- `gfs2_add_inode_blocks()` shifts by `inode->i_blkbits - SECTOR_SHIFT`; callers depend on valid block sizes and must avoid underflow.
- `gfs2_is_stuffed()` is a compact test over `i_height`; any future representation change for inline data must update this helper.
- `gfs2_localflocks()` changes file-operation selection across build configurations. Locking tests must cover both DLM and single-node builds.
- `gfs2_check_internal_file_size()` calls consistency handling on failure; callers should treat `-EIO` as filesystem metadata trouble, not a normal validation error.

## Test/Build Signals

- Build success confirms prototypes match implementations in `file.c` and `inode.c`.
- Runtime signals include correct operation table selection, correct block accounting in stat output, valid seek-data/seek-hole behavior, successful inode lookup by inum, and safe rejection of malformed internal inode sizes.
- Configuration coverage should include both `CONFIG_GFS2_FS_LOCKING_DLM` enabled and disabled.
