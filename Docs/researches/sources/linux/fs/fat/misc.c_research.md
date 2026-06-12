# Research: sources/linux/fs/fat/misc.c

## Purpose
`misc.c` contains shared FAT utilities: filesystem error policy, logging, FSINFO free-cluster flushing, chain extension, timestamp conversion/truncation, inode time updates, and buffer sync.

## Important APIs/Data Structures
- `__fat_fs_error()` implements mount-option-controlled error handling.
- `_fat_msg()` emits FAT-prefixed log messages.
- `fat_clusters_flush()` writes FAT32 FSINFO free/next cluster fields.
- `fat_chain_add()` appends newly allocated clusters to an inode chain.
- `fat_time_fat2unix()` and `fat_time_unix2fat()` convert FAT timestamps.
- `fat_truncate_atime()`, `fat_truncate_time()`, and `fat_update_time()` enforce FAT timestamp granularity.
- `fat_sync_bhs()` writes and waits for buffer-head arrays.

## Control Flow
Error reporting optionally logs, panics, or remounts read-only according to `errors=`. Cluster-chain extension finds the current EOF cluster, writes the previous last FAT entry to point at the new cluster, or installs the inode start cluster if the file was empty, then updates block counts.

Timestamp conversion applies FAT date/time field packing, the 1980-2107 date range, 2-second mtime granularity, optional centiseconds, and timezone offset. Atime truncation rounds to local midnight.

## Dependencies
The file depends on `fat.h` declarations, FAT entry access, inode sync, cluster cache invalidation, buffer-head IO, current time, and kernel timezone state when no explicit mount timezone is set.

## Integration Points
All FAT files use logging and error helpers. `dir.c`, `inode.c`, `file.c`, and namei code use timestamp helpers when creating, writing, truncating, and serializing entries. `fatent.c` marks FSINFO dirty, while inode writeback calls `fat_clusters_flush()` through the FSINFO inode path.

## Risks
Error policy can change filesystem writability at runtime. `fat_chain_add()` must keep inode cluster counts consistent with FAT chain state and invalidates cache on mismatch. Timestamp conversions have non-obvious timezone sign behavior and FAT's limited range. `fat_sync_bhs()` reports only the first observed IO failure after issuing writes.

## Test/Build Signals
`fat_test.c` directly covers checksum-adjacent timestamp conversion, clamping, centiseconds, and atime truncation. Runtime signals include FSINFO persistence, error handling under `errors=` options, file creation timestamps, mtime granularity, and synchronous directory operations.
