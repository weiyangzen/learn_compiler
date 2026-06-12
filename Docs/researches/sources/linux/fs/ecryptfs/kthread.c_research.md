# Research: sources/linux/fs/ecryptfs/kthread.c

## Purpose

`kthread.c` owns the eCryptfs helper kernel thread used to open lower files with read/write access when a direct open with the caller's credentials fails. This supports eCryptfs' design of keeping one lower file per lower inode for I/O.

## Important APIs/Data Structures

- `struct ecryptfs_open_req` contains the output lower-file pointer, lower path, completion, and queue linkage.
- Static `ecryptfs_kthread_ctl` stores shutdown flags, request-list mutex, request list, and wait queue.
- `ecryptfs_init_kthread()` starts `ecryptfs-kthread`.
- `ecryptfs_destroy_kthread()` marks the control state as shutting down, completes queued requests with `-EIO`, stops the thread, and wakes waiters.
- `ecryptfs_privileged_open()` tries to open the lower file directly and falls back to queued kthread open for read/write failures.

## Control Flow

The kthread waits freezeably for queued open requests or stop requests. When work is available, it removes each request from the queue, calls `dentry_open()` with `O_RDWR | O_LARGEFILE` and `current_cred()` from the kthread, stores the result, and completes the request.

The public open helper first tries `dentry_open()` with the provided caller credentials and `O_RDONLY` or `O_RDWR` depending on lower inode read-only state. If that succeeds or the target is read-only, it returns directly. If a read/write open fails, it queues a stack-allocated request, wakes the kthread, waits for completion, and returns any error stored in the output file pointer.

## Dependencies

This file depends on kernel kthreads, freezer support, completions, wait queues, dentry/path open APIs, mount/path references, and current credentials. It integrates through declarations in `ecryptfs_kernel.h`.

## Integration Points

`main.c` initializes this thread at module load and destroys it at module unload. `main.c` also calls `ecryptfs_privileged_open()` through `ecryptfs_init_lower_file()` when the first upper file references a lower inode. `file.c` indirectly depends on this path during regular file open.

## Risks

The queued request is stack allocated in `ecryptfs_privileged_open()`, so completion before returning is mandatory; the code enforces this with `wait_for_completion()`. Shutdown must complete every queued request to avoid sleepers. The helper opens with the kthread's credentials on fallback, so mistakes here affect privilege boundaries. Request path references are not explicitly refcounted in this file; it relies on the caller/lower dentry and mount lifetimes being stable while opening.

## Test/Build Signals

Build signals include successful kthread/freezer API usage and correct `dentry_open()` prototype. Runtime tests should cover opening lower files read/write, fallback behavior when direct write open fails, read-only lower files, concurrent opens, module unload while requests are queued, and suspend/freezer behavior if exercised by the kernel test environment.
