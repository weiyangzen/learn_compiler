# Research: sources/linux/io_uring/sync.c

## Purpose
Implements io_uring filesystem synchronization and allocation operations: `sync_file_range`, `fsync`/`fdatasync`, and `fallocate`.

## Important APIs/Data Structures
`struct io_sync` stores file, offset, length, flags, and mode. Public functions are `io_sfr_prep`, `io_sync_file_range`, `io_fsync_prep`, `io_fsync`, `io_fallocate_prep`, and `io_fallocate`.

## Control Flow
Prep functions reject unsupported SQE fields, read offsets/lengths/flags, validate operation-specific flag masks, and force async. Issue functions assert they are not running in nonblocking mode, call `sync_file_range`, `vfs_fsync_range`, or `vfs_fallocate`, and complete with the returned status. `io_fsync` computes an inclusive end offset unless length is zero.

## Dependencies
Depends on VFS sync/fallocate helpers, fsnotify for write-side effects, and core io_uring completion helpers.

## Integration Points
Operation dispatch maps sync opcodes to these prep/issue functions. All operations require a request file supplied by core file lookup.

## Risks
Offset/length overflow and flag validation are key ABI risks. These operations can block, so they must keep forcing async and avoid nonblocking issue.

## Test/Build Signals
Build validates VFS helper signatures. Runtime signals include fsync, fdatasync, sync_file_range, fallocate modes, invalid flags, negative offsets, and nonblocking retry behavior through io-wq.
