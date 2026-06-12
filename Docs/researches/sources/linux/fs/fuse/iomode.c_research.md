# Research: sources/linux/fs/fuse/iomode.c

## Purpose
Coordinates per-inode FUSE I/O modes so cached page-cache access, uncached/direct I/O, and passthrough backing-file I/O do not conflict on the same inode.

## Important APIs and Data Structures
- `fuse_file_io_open()` selects the mode for a newly opened FUSE file.
- `fuse_file_io_release()` drops the mode reference on close or final file release.
- `fuse_file_cached_io_open()` and `fuse_inode_uncached_io_start()` are the core cached/uncached state transitions.
- `fuse_inode_uncached_io_end()` exits uncached mode and wakes waiters.
- `struct fuse_inode::iocachectr` is the central counter: positive for cached users, negative for uncached users, and zero when idle.
- `FUSE_I_CACHE_IO_MODE`, `ff->iomode`, `ff->open_flags`, and optional `struct fuse_backing` track mode and passthrough ownership.

## Control Flow
Cached open waits while `iocachectr` is negative and no passthrough backing is installed, setting `FUSE_I_CACHE_IO_MODE` so new direct writes use an exclusive path and can drain. Once uncached users finish, it increments the cache counter and records `IOM_CACHED` on the file. If a passthrough backing appears while waiting, cached open fails.

Uncached start rejects a different backing file already associated with the inode, rejects active cached users, decrements the counter, and installs the backing file on the inode if this is the first passthrough user. End increments the counter, clears backing when the last uncached user exits, and wakes cached waiters.

`fuse_file_io_open()` skips mode tracking for DAX and no-open servers, validates passthrough consistency, normalizes `FOPEN_PARALLEL_DIRECT_WRITES`, and routes to passthrough or cached setup. Server misuse of open flags is surfaced as user-visible `-EIO`.

## Dependencies
Depends on FUSE inode and file state from `fuse_i.h`, spinlocks, wait queues, FUSE open flags, and optional passthrough helpers from `passthrough.c`. It also depends on DAX detection to bypass mode tracking.

## Integration Points
Open and release paths use this file to protect FUSE's page cache from concurrent direct or passthrough I/O modes. Passthrough setup calls into `fuse_passthrough_open()` and release calls back into passthrough cleanup through the file's `IOM_UNCACHED` state.

## Risks
The signed counter protocol is subtle: missed increments, decrements, or wakeups can deadlock cached opens or allow conflicting I/O. Passthrough requires all opens of an inode to agree on `FOPEN_PASSTHROUGH`; a server that mixes flags gets `-EIO`. Backing-file references must be paired carefully because the inode stores a single backing reference for multiple uncached users.

## Test and Build Signals
Build signals include availability of `FOPEN_PASSTHROUGH`, `CONFIG_FUSE_PASSTHROUGH`, and `struct fuse_backing` helpers. Runtime signals include cached opens waiting for direct I/O to drain, passthrough opens failing with `-EIO` on invalid server flags, and `direct_io_waitq` wakeups when the last uncached reference exits.
