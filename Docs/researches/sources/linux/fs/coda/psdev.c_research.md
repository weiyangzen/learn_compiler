# Research: sources/linux/fs/coda/psdev.c

## Purpose
This file implements the Coda pseudo-device character driver used for bidirectional communication between the kernel filesystem module and the Venus cache manager. It also owns module initialization/exit for the Coda filesystem.

## Important APIs/Data Structures
- `struct venus_comm coda_comms[MAX_CODADEVS]` stores per-minor queues, waitqueue, sequence number, open state, and mounted superblock pointer.
- `coda_hard` and `coda_timeout` tune signal behavior for synchronous upcalls.
- `coda_psdev_fops` exposes read, write, poll, ioctl, open, and release for `/dev/cfsN`.
- `CIOC_KERNEL_VERSION` returns `CODA_KERNEL_VERSION` to Venus.

## Control Flow
`coda_psdev_open()` rejects non-initial PID/user namespaces, validates the device minor, and initializes the selected `venus_comm` if unused. Kernel upcalls are queued on `vc_pending`; `coda_psdev_poll()` reports readability when pending requests exist.

`coda_psdev_read()` waits for a pending request, copies its input packet to Venus, and moves synchronous requests to `vc_processing`; asynchronous requests are freed immediately after delivery. `coda_psdev_write()` receives Venus replies. Downcall opcodes are dispatched to `coda_downcall()`. Normal replies are matched by `unique` against `vc_processing`, copied into the request buffer, and wake the sleeping kernel caller. `CODA_OPEN_BY_FD` replies convert Venus-provided file descriptors into kernel `struct file *` references.

Release aborts queued and processing requests, waking sleepers and freeing async requests.

## Dependencies
This file depends on Coda protocol layouts, `coda_downcall()` in `upcall.c`, sysctl setup in `sysctl.c`, filesystem registration from `inode.c`, and inode-cache helpers.

## Integration Points
It registers character devices under `CODA_PSDEV_MAJOR`, creates `cfs%d` device nodes through a class, initializes Coda sysctls, initializes the inode cache, and registers `coda_fs_type`.

## Risks
The request queue protocol is concurrency-sensitive: lost wakeups, unmatched unique IDs, or psdev release during an upcall can surface as aborted filesystem operations. The open-by-fd conversion returns `-EBADF` directly if `fget()` fails, after data copy, so Venus file descriptor validity is part of the ABI. Namespace restrictions are part of the trust model.

## Test/Build Signals
Important signals are module load creating Coda char devices, `CIOC_KERNEL_VERSION` success, Venus read/write round trips, downcall invalidation behavior, clean release waking blocked upcalls, and mount/unmount cycles across all minors.
