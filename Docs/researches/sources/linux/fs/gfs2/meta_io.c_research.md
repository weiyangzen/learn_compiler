# Research: sources/linux/fs/gfs2/meta_io.c

## Purpose
`meta_io.c` implements GFS2 metadata address-space writeback, metadata buffer lookup/creation, batched metadata reads, metadata wait/validation helpers, journal buffer wipe support, and metadata readahead. It is the buffer-head based I/O layer used by metadata, journal replay, and quota/statfs internals.

## Important APIs/Data Structures
- `gfs2_meta_aops` and `gfs2_rgrp_aops`: address-space operations for metadata and resource-group metadata mappings.
- `gfs2_getbuf`: locates or creates a buffer for a filesystem block in a glock address space or the superblock metadata address space.
- `gfs2_meta_new`: obtains a buffer for a new metadata block and initializes the metadata magic.
- `gfs2_meta_read`: starts synchronous or asynchronous metadata reads, optionally with one-block readahead.
- `gfs2_meta_wait`: waits for a buffer read and converts failed metadata reads into `-EIO`.
- `gfs2_journal_wipe`: removes freed/deleted blocks from journal tracking and clears buffer state.
- `gfs2_meta_buffer`: reads and validates a metadata block type.
- `gfs2_meta_ra`: performs extent readahead and returns the first buffer.

## Control Flow
Metadata buffers are indexed by filesystem block number into a folio and buffer slot. `gfs2_getbuf` creates buffers as needed, maps them to the superblock block device, and returns a referenced `buffer_head`. New metadata blocks pass through `meta_prep_new`, which clears dirty state, marks the buffer uptodate, and writes the GFS2 magic.

Reads are coalesced by `gfs2_meta_read`: it locks the target buffer, queues it if stale, optionally queues the next block for readahead, submits one or two buffers through `gfs2_submit_bhs`, and waits when `DIO_WAIT` is set. `gfs2_submit_bhs` packs consecutive buffers into bios and dispatches completion through `gfs2_meta_read_endio`.

Writeback iterates dirty folios with `writeback_iter`, locks dirty mapped buffers, marks them async-write, submits each with metadata/prio flags, and ends folio writeback if no buffers were submitted.

`gfs2_journal_wipe` first removes matching buffers from AIL1 and then walks the block range, removing metadata or jdata buffers from the active journal using `gfs2_remove_from_journal`.

## Dependencies
This file uses Linux buffer-head, folio/page-cache, writeback, bio, block I/O, and memory-management APIs. It depends on GFS2 glocks, glops, inode mapping, log/journal removal, log operation pinning, resource groups, transactions, utility checks, and trace support.

## Integration Points
- `lops.c` uses `gfs2_meta_new` for replay targets and `gfs2_meta_ra` for journal reads.
- `recovery.c` uses `gfs2_meta_ra` indirectly through `gfs2_replay_read_block` and `gfs2_meta_inode_buffer` for statfs recovery.
- `log.c` uses `gfs2_mapping2sbd` through the header and `gfs2_remove_from_journal` interactions.
- `quota.c` and `ops_fstype.c` use metadata reads for quota-change files, quota files, statfs files, and mount-time inode setup.

## Risks
- Buffer lifetime is delicate: `gfs2_getbuf` returns referenced buffers after unlocking and releasing folios.
- Nonblocking writeback redirties folios when buffers cannot be locked; repeated contention can delay metadata writeout.
- Journal wipe must hold log and AIL locks while removing journal state; missing a buffer can replay freed data later.
- Read completion dispatch assumes buffer layout within folios matches submitted bio segments.
- Failed metadata reads inside touched transactions call `gfs2_io_error_bh`, which can escalate to filesystem withdraw.

## Test/Build Signals
- Metadata-heavy workloads should exercise `gfs2_aspace_writepages` and async buffer completion.
- Journal replay and inode lookup paths should validate `gfs2_meta_read`, `gfs2_meta_buffer`, and `gfs2_meta_ra`.
- Deletion/truncate tests should exercise `gfs2_journal_wipe` and confirm stale blocks are not replayed.
- Build errors here often show as missing prototypes in `meta_io.h` or changed buffer-head/folio APIs.
