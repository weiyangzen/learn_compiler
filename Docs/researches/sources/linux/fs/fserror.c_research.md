# Research: sources/linux/fs/fserror.c

## Purpose
`fserror.c` implements asynchronous filesystem error reporting. It lets filesystems queue structured error events from potentially atomic contexts, deliver them later to `super_operations::report_error` and fsnotify, and coordinate event drainage during unmount.

## Important APIs and Data Structures
The external APIs are `fserror_mount()`, `fserror_unmount()`, and `fserror_report()`. Events are represented by `struct fserror_event`, allocated from the static `fserror_events_pool`. The superblock field `s_pending_errors` is used as a biased refcount to prevent teardown while queued events are live.

## Control Flow
`fserror_mount()` initializes `s_pending_errors` to one, reserving the zero state for unmount drainage. `fserror_report()` validates the inode/superblock relationship and negative error number, allocates an event with `fserror_alloc_event()`, copies event fields, optionally grabs the inode with `igrab()`, and schedules `fserror_worker()`. The worker checks `SB_ACTIVE`, invokes `sb->s_op->report_error()` if present, sends an `FS_ERROR` fsnotify event, drops the inode reference, and returns the event to the mempool. `fserror_unmount()` drops the mount bias and waits for pending events to drain.

## Dependencies
The file depends on fsnotify, workqueues, refcount helpers, mempool allocation, superblock operations, and inode refcounting. Initialization is registered with `fs_initcall()`.

## Integration Points
Filesystems call `fserror_report()` when they detect media, metadata, or I/O errors. Userspace receives events through fsnotify. Filesystems can implement `report_error` for filesystem-specific side effects or telemetry.

## Risks
The pending-error refcount ordering is tied to superblock activation and shutdown ordering. Event allocation can fail, in which case the code rate-limits a lost-report message. Since callbacks run asynchronously, event fields must remain valid or be explicitly referenced, as with `igrab()` for inodes.

## Test/Build Signals
Signals include successful `fs_initcall` mempool creation, fsnotify `FS_ERROR` delivery tests, unmount tests with in-flight reports, and rate-limited kernel logs for lost events under allocation pressure.
