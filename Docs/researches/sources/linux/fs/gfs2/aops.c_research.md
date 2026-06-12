# Research: sources/linux/fs/gfs2/aops.c

## Purpose
Implements GFS2 address-space operations for reading, readahead, writeback, journaled-data writeback, block mapping for `bmap`, folio invalidation/release, and filesystem-space adjustment after grow operations.

## Important APIs and Data Structures
- `gfs2_set_aops()` selects normal or journaled-data address-space operations for an inode.
- `gfs2_jdata_writeback()` writes checked journaled-data folios while requiring the inode glock exclusive.
- `gfs2_internal_read()` reads GFS2 internal files through the page cache.
- `adjust_fs_space()` recalculates statfs information after rindex growth.
- `gfs2_aops` uses iomap read/writeback helpers for normal data.
- `gfs2_jdata_aops` uses buffer-head paths and GFS2 transaction hooks for journaled data.

## Control Flow
Normal writeback calls `iomap_writepages()` with `gfs2_writeback_ops` and forces AIL flushing if no pages were written. Journaled-data writeback batches dirty folios, starts a GFS2 transaction before locking folios, marks checked folios as journal data buffers, writes them through block helpers, and flushes the log for synchronous writeback before retrying.

Reads use iomap for non-journaled data when possible, stuffed-inode copying for inline data, and `mpage_read_folio()` for journaled-data files. Readahead skips stuffed files, uses mpage for journaled data, and iomap for normal data. Folio invalidation/release in journaled mode removes dirty/pinned buffer state from GFS2 journals and AIL lists before buffers can be freed.

`adjust_fs_space()` starts a transaction, totals resource-index space, computes newly available blocks relative to master/local statfs counters, records the statfs change, updates the master statfs inode, invalidates rindex freshness, and ends the transaction.

## Dependencies
Depends on Linux folio, buffer-head, writeback, mpage, iomap, and trace writeback APIs. GFS2 dependencies include block mapping from `bmap.c`, glocks, log/AIL handling, metadata I/O, quota/resource groups, transactions, superblock state, and utility assertions.

## Integration Points
Installed into inodes by `gfs2_set_aops()`. Normal mode integrates with iomap operations exported by `bmap.c`; journaled mode integrates with GFS2's log and transaction layer. Internal metadata files use `gfs2_internal_read()` to consume these read paths.

## Risks
Journaled-data writeback must start transactions before folio locks to avoid lock-order problems. Folio release must not free buffers still referenced by transactions, pinned journal buffers, or revoke lists. Stuffed file handling differs from normal block-backed files and must stay aligned with unstuffing in `bmap.c`.

## Test and Build Signals
Runtime signals include correct reads of stuffed and unstuffed files, successful writeback in ordered/writeback and journaled modes, no balance_dirty_pages loops when AIL flush is forced, and no release of pinned journal buffers. Build signals include matching `gfs2_iomap_ops` and `gfs2_writeback_ops` declarations from `bmap.h`.
