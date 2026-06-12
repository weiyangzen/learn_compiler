# Research: sources/linux/fs/ubifs/super.c

## Purpose
`super.c` is the UBIFS VFS and module lifecycle hub. It implements mount/remount/unmount, superblock operations, inode allocation/read/write/eviction glue, mount-option parsing, UBI volume opening, per-mount `struct ubifs_info` allocation, global shrinker registration, sysfs/debugfs/compressor initialization, and filesystem registration.

## Important APIs and Data Structures
- `ubifs_iget()` loads an inode from TNC, validates it, initializes VFS inode operations, and attaches inline data for symlinks, xattrs, and device nodes.
- `ubifs_super_operations` wires VFS callbacks: inode allocation/free, writeback, eviction, statfs, dirty inode, option display, sync, and put-super.
- `mount_ubifs()` performs the full UBIFS mount sequence.
- `ubifs_umount()`, `ubifs_put_super()`, `ubifs_remount_rw()`, and `ubifs_remount_ro()` manage teardown and mode transitions.
- `ubifs_parse_param()` and `ubifs_fs_context` manage mount parameters such as `bulk_read`, data CRC checking, compression override, authentication key/hash, and assert behavior.
- `open_ubi()`, `alloc_ubifs_info()`, `ubifs_fill_super()`, `ubifs_get_tree()`, and `kill_ubifs_super()` integrate UBIFS with VFS fs_context and UBI volume APIs.
- `ubifs_init()` and `ubifs_exit()` manage module-level resources: inode slab, shrinker, compressors, debugfs, sysfs, and filesystem registration.

## Control Flow
Mount begins in `ubifs_get_tree()`: validate the source, open the UBI volume read-only for discovery, allocate `ubifs_info`, find or create a VFS superblock via `sget_fc()`, and call `ubifs_fill_super()` for new mounts.

`ubifs_fill_super()` reopens the UBI volume read-write, transfers parsed options into `c`, configures backing device info, VFS superblock fields, xattr and fscrypt hooks, then calls `mount_ubifs()` under `umount_mutex`. After successful UBIFS internal mount, it reads the root inode and creates the root dentry.

`mount_ubifs()` is the main staged initializer. It initializes early constants and debugging, registers sysfs, checks empty/read-only state, allocates buffers, initializes authentication, reads the superblock, checks compressor availability, initializes superblock-derived constants and write buffers, starts the background thread for writable mounts, reads the master node, initializes LPT, runs free-space fixup, marks the master dirty for writable clean mounts, persists pending superblock updates, replays the journal, mounts orphans, handles recovery/GC/log space, inserts the instance into `ubifs_infos`, runs debug checks, and emits mount information. Each failure label unwinds the initialized subset.

Unmount in `ubifs_put_super()` locks `umount_mutex`, stops background work, synchronizes write buffers, writes a clean master node unless fatal media errors prevent it, calls `ubifs_umount()`, closes UBI, and unlocks. Remount paths allocate or free writable-only resources and complete deferred recovery when moving from read-only to read-write.

Module init performs compile-time layout assertions, creates the inode slab, allocates/registers the shrinker, initializes compressors/debugfs/sysfs, and registers the filesystem. Module exit reverses these and warns if mounted instances or clean znodes remain.

## Dependencies
This file depends on nearly every UBIFS subsystem: superblock (`sb.c`), master, log, journal, recovery, LPT/lprops, orphan handling, TNC, compressors, authentication, debugfs/sysfs, write buffers, budgeting, GC, xattrs, fscrypt, and directory/file operations.

Kernel dependencies include VFS superblock and inode APIs, fs_context/fs_parser, UBI volume open/close/info APIs, shrinker API, slab/RCU, kthreads, writeback, user namespace ID helpers, and module init/exit machinery.

## Integration Points
`sb.c` is called from the mount path for superblock read/write, space fixup, and feature flags. `sysfs.c` is initialized at module init and per mount. `shrinker.c` is registered at module init and uses the `ubifs_infos` list updated here. `tnc.c` and `tnc_commit.c` rely on buffers, mutexes, counters, and commit state initialized here.

The VFS calls into `ubifs_super_operations` for writeback, eviction, sync, statfs, and unmount. UBI enforces volume access rules and supplies volume geometry. The background thread and commit subsystem are launched and stopped from this file.

## Risks
- Mount ordering is critical. Many subsystems depend on fields initialized by earlier stages, especially geometry, authentication, LPT, master, and write-buffer state.
- Error unwinding must match successful initialization exactly; missed cleanup leaks buffers, kobjects, UBI references, background threads, or list entries.
- Remount read-only/read-write transitions allocate and free different resource sets. Partial failures must restore `ro_mount`, stop threads, free buffers, and leave LPT state coherent.
- `ubifs_iget()` validates on-flash inode data before exposing VFS operations. Any omitted validation can become a filesystem corruption or security issue.
- Global resources in `ubifs_init()` and `ubifs_exit()` must align with shrinker and sysfs users; unloading while mounted is guarded by warnings but still depends on normal module reference rules.
- Mount-option reconfiguration ignores auth key/hash on remount; changing assumptions here could break authenticated mounts.

## Test and Build Signals
- Build signals include the `BUILD_BUG_ON()` node-layout checks, module compilation, and config combinations for atime, authentication, fscrypt, compressors, and debug checks.
- Mount tests should cover source syntaxes accepted by `open_ubi()`, duplicate mounts, read-only vs read-write conflicts, empty volumes, read-only media, and silent probing.
- Failure-injection tests should target each `mount_ubifs()` allocation and subsystem-init step to verify unwind paths.
- Remount tests should cover R/O to R/W with deferred recovery, R/W to R/O clean master write, superblock pending writes, and bulk-read toggling.
- Inode tests should cover regular files, directories, symlinks, special files, xattr inodes, malformed inode sizes, invalid compression types, and invalid inline-data lengths.
