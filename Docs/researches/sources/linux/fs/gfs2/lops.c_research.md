# Research: sources/linux/fs/gfs2/lops.c

## Purpose
`lops.c` implements GFS2 log operation backends for metadata buffers, journaled data buffers, and revokes. It serializes transaction contents into log descriptors and log blocks, pins/unpins buffers around journal I/O, scans journal descriptors during recovery, and replays valid blocks while honoring revoke records.

## Important APIs/Data Structures
- `gfs2_pin`: marks a buffer pinned, removes already-written AIL buffers from active state, and increments `sd_log_pinned`.
- `gfs2_log_incr_head`, `gfs2_log_bmap`, `gfs2_log_write`, `gfs2_log_submit_write`: low-level journal block addressing and bio submission helpers.
- `gfs2_find_jhead`: scans journal extents using page-cache folios and bios to find the latest valid log header.
- `gfs2_drain_revokes`: frees pending revoke records after commit or withdraw drain.
- Log operation instances: `gfs2_buf_lops`, `gfs2_revoke_lops`, `gfs2_databuf_lops`, exported through `gfs2_log_ops`.
- Descriptor and replay state uses `struct gfs2_log_descriptor`, `struct gfs2_bufdata`, `struct gfs2_jdesc`, and `struct gfs2_log_header_host`.

## Control Flow
Before commit, metadata and jdata callbacks call `gfs2_before_commit`, which sorts buffers by block number, emits one or more log descriptors, and writes each buffer or escaped copy to the journal. Revoke callbacks call `gfs2_flush_revokes`, build revoke descriptors, and write revoke block numbers. After commit, buffer callbacks unpin each logged buffer and attach it to AIL tracking; revoke callbacks drain revoke memory.

Recovery scans in two passes. Pass 0 lets revoke ops collect revoke records and initializes counters. Pass 1 lets metadata and journaled-data ops replay non-revoked blocks to their in-place disk locations. Metadata replay validates block metatypes and logs obsolete resource-group replay diagnostics. Journaled data replay handles escaped data by restoring a leading `GFS2_MAGIC` word when needed.

Log I/O is bio-based. `gfs2_log_write` coalesces sequential log writes into `jd_log_bio`; `gfs2_end_log_write` handles journal I/O failures, unlocks buffer-backed folio segments, frees mempool pages, and wakes waiters when in-flight I/O drains.

## Dependencies
This file depends on Linux bio, buffer-head, folio, mempool, block device, list sorting, and filesystem page-cache APIs. It integrates with GFS2 block mapping, directory, glock, glops, logging, metadata I/O, recovery, resource groups, transactions, utility, and trace infrastructure.

## Integration Points
- `log.c` invokes `lops_before_commit` and `lops_after_commit` through the operation table declared in `lops.h`.
- `recovery.c` calls `lops_before_scan`, `lops_scan_elements`, and `lops_after_scan` while iterating journal descriptors.
- `meta_io.c` provides `gfs2_meta_new` and `gfs2_meta_ra` used for replay targets and log reads.
- Resource-group code is touched through `maybe_release_space` when unpinning rgrp buffers.
- Journal descriptor extents are mapped by mount/recovery code and used by `gfs2_log_bmap` and `gfs2_find_jhead`.

## Risks
- The escaped-buffer path copies data through a mempool page and clears/restores magic words; mistakes can corrupt journal replay data.
- Bio completion handles both page-cache buffers and mempool pages; wrong ownership assumptions can leak pages or leave buffers locked.
- `gfs2_find_jhead` relies on correct folio reference balancing while submitting batched reads.
- Replay must honor revokes with wraparound logic from `recovery.c`; otherwise freed blocks can be incorrectly restored.
- Rgrp buffer unpin may release clone bitmap state and issue discards, so ordering with local rgrp locks matters.

## Test/Build Signals
- Journal replay tests should report found/replayed metadata blocks, data blocks, and revoke tags.
- I/O error tests should set `sd_log_error`, withdraw the filesystem, and wake log flush waiters.
- Mixed metadata, journaled-data, revoke, and escaped-block transactions exercise all three log operation implementations.
- Recovery tests with dirty journals verify the two-pass scan and clean-journal write.
