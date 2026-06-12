# Research: sources/linux/fs/gfs2/lops.h

## Purpose
`lops.h` declares the log operation table and low-level log helpers used by GFS2's commit and recovery code. It also provides inline dispatchers that call each registered log operation before/after commit and before/during/after recovery scans.

## Important APIs/Data Structures
- `gfs2_log_ops`: null-terminated array of `struct gfs2_log_operations` implemented in `lops.c`.
- `buf_limit` and `databuf_limit`: compute descriptor capacity for metadata and journaled data buffers.
- `lops_before_commit` and `lops_after_commit`: iterate operation callbacks around commit.
- `lops_before_scan`, `lops_scan_elements`, `lops_after_scan`: iterate operation callbacks during journal recovery.
- Exported helpers include `gfs2_log_incr_head`, `gfs2_log_bmap`, `gfs2_log_write`, `gfs2_log_submit_write`, `gfs2_pin`, `gfs2_find_jhead`, and `gfs2_drain_revokes`.

## Control Flow
Commit code calls the before-commit dispatcher to let each operation serialize its data into the journal, then calls the after-commit dispatcher to unpin/free state. Recovery code calls scan dispatchers once per pass; `lops_scan_elements` stops and returns the first callback error.

## Dependencies
The header depends on Linux list types and GFS2 in-core structures. It assumes `struct gfs2_log_operations` is available through `incore.h` and that block/bio/page types are visible to including C files.

## Integration Points
- `log.c` uses commit dispatchers and low-level log write helpers.
- `recovery.c` uses scan dispatchers when walking active journal descriptors.
- `lops.c` supplies the operation table and helper implementations.

## Risks
- `lops_after_scan` checks `lo_before_scan` before calling `lo_after_scan`; this mirrors the file's current code and means operations without `lo_before_scan` are skipped even if they define `lo_after_scan`.
- Descriptor limits must match on-disk layout assumptions; callers use these helpers for reservation and serialization sizing.
- Dispatch order is significant because data, metadata, and revokes interact during replay.

## Test/Build Signals
- Compile-time coverage requires all prototypes to match `lops.c`.
- Recovery tests should exercise both scan passes and callback error propagation.
- Commit tests with metadata, data, and revokes validate dispatcher order and descriptor limits.
