# Research: sources/linux/fs/fat/fatent.c

## Purpose
`fatent.c` implements low-level FAT table entry access for FAT12, FAT16, and FAT32, plus cluster allocation, freeing, free-space counting, and discard trimming.

## Important APIs/Data Structures
- `struct fatent_operations` abstracts entry block lookup, pointer setup, get, put, and sequential next operations by FAT width.
- `fat12_ops`, `fat16_ops`, and `fat32_ops` encode format-specific entry handling.
- `fat_ent_access_init()` chooses the operation table and initializes `fat_lock`.
- `fat_ent_read()` and `fat_ent_write()` are the core entry accessors.
- `fat_alloc_clusters()` allocates and chains free clusters.
- `fat_free_clusters()` clears a chain and optionally issues discard.
- `fat_count_free_clusters()` scans the FAT for free entries.
- `fat_trim_fs()` trims free cluster ranges for FITRIM.

## Control Flow
Entry reads validate the cluster number, compute the FAT block and offset, reuse currently held buffers when possible, and decode through the selected operation table. Writes update the in-memory FAT entry, optionally sync primary FAT buffers, and mirror changed blocks to all FAT copies.

Allocation scans from `prev_free + 1`, wraps at `max_cluster`, marks entries EOF as they are claimed, links each previous entry to the next, updates free-cluster accounting, mirrors dirty FAT blocks, and rolls back by freeing the partial chain on error. Freeing walks the existing chain, marks entries free, batches dirty buffers, mirrors them, and updates FSINFO dirty state.

## Dependencies
This file depends on `fat.h` for geometry, `struct fat_entry`, error helpers, cluster/block conversion, and metadata buffer tracking. It uses block device discard, buffer-head IO, mutexes, and scheduling helpers.

## Integration Points
`cache.c` reads FAT entries while resolving cluster chains. `inode.c`, `file.c`, and `dir.c` allocate or free clusters through these APIs. `misc.c` calls FAT entry helpers when extending chains. `file.c` exposes `fat_trim_fs()` through FITRIM.

## Risks
FAT12 entries can span block boundaries and require special locking and two-buffer handling. Mirroring multiple FAT copies can fail after the primary copy was dirtied. Allocation has a fixed `MAX_BUF_PER_PAGE / 2` cluster limit per call. Free-space counters may be unknown or stale and must be validated. Discard operations are best-effort in some paths and must not corrupt accounting.

## Test/Build Signals
There are no direct KUnit tests for FAT entry mutation. Signals come from mount, write, truncate, fsync, statfs, FITRIM, and filesystem consistency checks. Build requires all three FAT operation tables and shared `fat_entry` helpers to match `fat.h`.
