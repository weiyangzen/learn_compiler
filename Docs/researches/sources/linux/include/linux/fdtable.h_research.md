# Research: sources/linux/include/linux/fdtable.h

## Purpose
This header defines internal file descriptor table structures and helper accessors used by the VFS and process file table code.

## Important APIs/Data Structures
`struct fdtable` stores `max_fds`, the RCU-protected file pointer array, close-on-exec bitmap, open-fd bitmap, and fullness bitmap. `struct files_struct` stores the process file table, resize state, lock, next fd, embedded initial bitmaps, and initial fd array. Helpers include `files_fdtable`, `files_lookup_fd_raw`, `files_lookup_fd_locked`, `close_on_exec`, `put_files_struct`, `unshare_files`, `dup_fd`, `do_close_on_exec`, `iterate_fd`, `close_fd`, and `file_close_fd`.

## Control Flow
Lookups dereference the current fdtable under RCU or `file_lock`, mask fd indexes with `array_index_mask_nospec`, and return a file pointer or NULL. Resize, duplication, close-on-exec, and iteration flow through external VFS implementations declared here.

## Dependencies
It depends on spinlocks, RCU, nospec helpers, `linux/fs.h`, atomics, wait queues, and basic kernel types.

## Integration Points
Process fork/exec, descriptor allocation, close, fd lookup, and file iteration all use this internal contract. Public users normally include `linux/file.h` instead.

## Risks
FD table access is concurrency-sensitive. Missing RCU/file-lock protection or failing nospec masking can cause UAFs, stale descriptor lookup, or speculative out-of-bounds reads.

## Test/Build Signals
Build signals include VFS, exec, fork, and descriptor management code. Runtime signals include fork/exec fd inheritance, close-on-exec, concurrent fd lookup/close, and high-fd resize tests.
