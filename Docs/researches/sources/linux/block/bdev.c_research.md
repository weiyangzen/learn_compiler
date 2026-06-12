# Research: sources/linux/block/bdev.c

## Purpose
This file is the block-device VFS core. It owns the pseudo-filesystem backing `struct block_device`, open/close and claim semantics, block-size management, freeze/thaw operations, cache invalidation, device lookup, and statx support for block device files.

## Important APIs/Data Structures
- Core wrapper types: `struct bdev_inode` embeds `struct block_device` plus the VFS inode; helpers `BDEV_I`, `BD_INODE`, `I_BDEV`, and `file_bdev` convert between views.
- Exported operations include `invalidate_bdev`, `truncate_bdev_range`, `bdev_validate_blocksize`, `set_blocksize`, `sb_set_blocksize`, `sb_min_blocksize`, `sync_blockdev*`, `bdev_freeze`, `bdev_thaw`, `bd_prepare_to_claim`, `bd_abort_claiming`, `bdev_file_open_by_dev`, `bdev_file_open_by_path`, `bdev_fput`, `lookup_bdev`, `bdev_mark_dead`, `disk_live`, and `block_size`.
- Global infrastructure: `bdev_lock`, `bdev_cachep`, `blockdev_superblock`, `blockdev_mnt`, and the pseudo-filesystem `bd_type`.
- Open/claim state is tracked in `struct block_device` fields such as `bd_openers`, `bd_holder`, `bd_holder_ops`, `bd_claiming`, `bd_writers`, and `bd_fsfreeze_count`.

## Control Flow
- Early sections handle page cache and geometry: `invalidate_bdev`, `kill_bdev`, blocksize validation, and blocksize reconfiguration with inode and invalidate locking.
- Freeze/thaw uses `bd_fsfreeze_mutex` plus `bd_holder_ops->{freeze,thaw}` if a holder provides them, otherwise it falls back to syncing the mapping.
- Pseudo-filesystem setup (`bdev_cache_init`, `bdev_alloc_inode`, `bdev_free_inode`, `bdev_alloc`, `bdev_add`) creates the internal inode-backed representation for block devices.
- Exclusive claiming is a two-phase protocol: `bd_prepare_to_claim` reserves `bd_claiming`, `bd_finish_claiming` installs holders and counts, and `bd_end_claim`/`bd_abort_claiming` unwind state.
- Opening flows through `bdev_permission` -> `blkdev_get_no_open` -> `bdev_open`, which blocks events, checks disk liveness/module refs, opens whole disks or partitions, accounts writer restrictions, and optionally finalizes exclusive claims.
- Closing flows through `bdev_release` and `bdev_fput`, which release write access, claims, open counts, mapping state, and driver module references.
- The tail of the file exposes path lookup, dead-device notification, bulk sync across all block-device inodes, and `statx` alignment/atomic-write reporting.

## Dependencies
- Pulls in a broad mix of VFS, MM, writeback, mount, security, cgroup-device, and block-layer headers.
- Relies on `struct gendisk` operations (`open`, `release`) and holder callbacks supplied by filesystems or drivers.
- Uses pseudo-fs helpers from `../fs/internal.h` and standard block-layer helpers from `blk.h`.

## Integration Points
- This is a central integration layer between VFS file objects, block drivers, partitions, filesystems, and device-cgroup permission enforcement.
- The holder protocol is how higher layers such as loop or filesystems enforce exclusive ownership and special freeze/mark-dead behavior.
- The `bdev_allow_write_mounted` boot parameter links Kconfig policy to runtime open/write gating.
- `bdev_statx` feeds user-visible `statx(2)` results for block devices.

## Risks
- The code combines multiple lock domains (`bdev_lock`, `open_mutex`, inode locks, holder locks, seqless atomic counts), so ordering mistakes would create deadlocks or use-after-free bugs.
- Open/claim state is subtle, especially for partitions versus whole devices and nested exclusive opens by the same holder.
- Block-size changes deliberately invalidate page cache to avoid folio geometry crashes; any regression there can become memory-corruption or read-path failures.
- Event blocking for write holders must be released correctly or media-change polling can remain suppressed.

## Test/Build Signals
- Successful build requires the full VFS and block infrastructure contract to match this file's exported symbols and helper calls.
- High-value runtime tests include exclusive claim conflicts, freeze/thaw nesting, partition versus whole-disk open paths, mounted-write restriction behavior, and blocksize changes under I/O.
- `statx`, `lookup_bdev`, and dead-device handling provide additional user-visible signals that this plumbing is wired correctly.
