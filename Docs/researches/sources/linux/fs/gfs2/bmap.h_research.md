# Research: sources/linux/fs/gfs2/bmap.h

## Purpose
Declares the GFS2 block-mapping, allocation, truncate, journal extent, and iomap interfaces used across the filesystem.

## Important APIs and Data Structures
- `gfs2_write_calc_reserv()` estimates data and indirect block reservations for writes.
- Extern operation tables: `gfs2_iomap_ops`, `gfs2_iomap_write_ops`, and `gfs2_writeback_ops`.
- Public helpers include `gfs2_unstuff_dinode()`, `gfs2_block_map()`, `gfs2_iomap_get()`, `gfs2_iomap_alloc()`, `gfs2_get_extent()`, `gfs2_alloc_extent()`, `gfs2_setattr_size()`, `gfs2_truncatei_resume()`, `gfs2_file_dealloc()`, `gfs2_write_alloc_required()`, `gfs2_map_journal_extents()`, `gfs2_free_journal_extents()`, and `__gfs2_punch_hole()`.

## Control Flow
The header has no runtime control flow. Its inline reservation helper computes a conservative number of data blocks and indirect blocks by scaling through direct and indirect pointer fanout.

## Dependencies
Depends on Linux iomap declarations and GFS2 inode/superblock helpers from `inode.h`. The inline helper assumes valid non-directory GFS2 inodes and uses superblock pointer counts.

## Integration Points
Included by address-space, directory, file, inode, journal, and recovery code needing block mapping or file size manipulation. The operation table declarations connect `bmap.c` to iomap users.

## Risks
Reservation math is intentionally conservative; underestimation would break transaction reservation safety, while large overestimation can reduce allocation concurrency. API callers must hold the locks and reservations expected by the implementation.

## Test and Build Signals
Build signals are matching declarations for all exported functions and operation tables. Runtime signals include correct reservation behavior for writes and successful users of iomap/block-map helpers.
