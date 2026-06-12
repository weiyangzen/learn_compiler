# Research: sources/linux/fs/ubifs/io.c

## Purpose
`io.c` implements UBIFS low-level I/O helpers, media-node preparation and validation, CRC handling, read-only-on-error transitions, and journal write-buffer support. It is the common boundary between UBIFS metadata/journal code and UBI LEB operations.

## Important APIs and Data Structures
- `ubifs_ro_mode()` marks the filesystem read-only after a serious write-side error and disables `no_chk_data_crc`.
- `ubifs_leb_read()`, `ubifs_leb_write()`, `ubifs_leb_change()`, `ubifs_leb_unmap()`, `ubifs_leb_map()`, and `ubifs_is_mapped()` wrap UBI operations with UBIFS assertions, debug recovery hooks, logging, and read-only transitions.
- `ubifs_check_node()` validates UBIFS node magic, type, length ranges, and CRC, with data-node CRC skipping controlled by mount/recovery state.
- `ubifs_init_node()`, `ubifs_crc_node()`, `ubifs_prepare_node_hmac()`, `ubifs_prepare_node()`, and `ubifs_prep_grp_node()` fill common headers, sequence numbers, padding, CRCs, HMACs, and node group markers.
- `struct ubifs_wbuf` operations include `ubifs_wbuf_init()`, `ubifs_wbuf_seek_nolock()`, `ubifs_wbuf_write_nolock()`, `ubifs_wbuf_sync_nolock()`, `ubifs_bg_wbufs_sync()`, and `ubifs_sync_wbufs_by_inode()`.
- `ubifs_read_node()` and `ubifs_read_node_wbuf()` read validated nodes, with the latter overlaying unwritten data still sitting in a write-buffer.

## Control flow
Write-side callers prepare nodes by initializing the common header, assigning a monotonically increasing sequence number, optionally inserting HMAC data, adding padding, and computing CRCs. They then write either directly with `ubifs_write_node_hmac()`/`ubifs_write_node()` or through a journal write-buffer via `ubifs_wbuf_write_nolock()`.

The write-buffer path first checks there is enough LEB space for the aligned node. Small writes are copied into the buffer and flushed when full; large writes flush any existing buffer contents, write full max-write-size chunks directly, and keep the trailing partial chunk buffered. Timers mark buffers needing background sync; background sync scans all journal heads, locks only idle buffers, and flushes those whose timer expired.

`ubifs_wbuf_sync_nolock()` writes only the used portion rounded to `c->min_io_size`, pads the tail, advances the offset, recalculates the buffer size so future flushes realign to `c->max_write_size`, resets inode tracking, and invokes the sync callback for space accounting.

Read-side callers either read directly from UBI and validate the node or, when a requested location overlaps a live write-buffer, combine on-media bytes with buffered bytes before validating type, length, magic, and CRC.

## Dependencies
- Directly depends on UBI APIs: `ubi_read()`, `ubi_leb_write()`, `ubi_leb_change()`, `ubi_leb_unmap()`, `ubi_leb_map()`, and `ubi_is_mapped()`.
- Uses Linux primitives including CRC32, hrtimers, mutexes, spinlocks, slab allocation, and VFS inode flags.
- Uses UBIFS debug/recovery wrappers such as `dbg_leb_write()`, `dbg_leb_change()`, and `dbg_is_tst_rcvry()`.
- Uses authentication helpers `ubifs_node_insert_hmac()` and auth-aware callers via `ubifs_prepare_node_hmac()`.
- Supplies write-buffer APIs consumed heavily by journal, log, GC, commit, lprops debug checks, and fsync paths.

## Integration points
- Journal code reserves and writes through `struct ubifs_wbuf`, then uses inode tracking so `ubifs_sync_wbufs_by_inode()` can honor inode synchronization semantics.
- GC synchronizes non-GC write-buffers before unmapping source LEBs and uses the GC head write-buffer for moved nodes.
- Log and commit paths rely on direct node writes and LEB unmap/change wrappers for recovery-safe log updates.
- Scanner/replay/recovery paths rely on `ubifs_check_node()` and node padding conventions to parse media contents.
- Space accounting is updated through write-buffer sync callbacks after flushes.

## Risks
- Alignment mistakes across 8-byte node alignment, `min_io_size`, and `max_write_size` can corrupt node boundaries or waste unexpected flash space.
- Skipping data CRCs is safe only outside mount/recovery/remount paths and only when callers do not force CRC checking.
- Write-buffer overlap reads must copy exactly the unwritten suffix, otherwise reads can mix stale media and new journal data.
- Any write/map/unmap failure moves UBIFS to read-only mode; callers must propagate errors and avoid continuing mutation.
- Sequence-number overflow is treated as end-of-life; tests that simulate high sequence numbers should verify read-only behavior.

## Test/build signals
- Build signals include UBIFS with encryption/authentication options and debug recovery hooks.
- Runtime tests should exercise direct node read/write, write-buffer partial flushes, background timer sync, sync-by-inode, and overlap reads.
- Fault injection should cover `-EBADMSG`, bad magic, bad node type, bad lengths, CRC mismatches, UBI write/unmap failures, and `-EROFS` after `ro_error`.
- Power-cut and replay tests should verify padding nodes, grouped nodes, write-buffer flush ordering, and recovery-safe direct log writes.
