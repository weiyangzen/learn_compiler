# Research: sources/linux/arch/um/drivers/ubd_kern.c

## Purpose
Full UML block device driver, including device configuration, COW/backing-file handling, blk-mq request submission, and the host-side helper-thread I/O engine appended at the bottom of the file.

## Important APIs/data structures
Key structures are `struct ubd`, `struct cow`, `struct io_thread_req`, and `struct io_desc`. Major routines include `ubd_setup_common`, `ubd_open_dev`, `ubd_add`, `ubd_remove`, `ubd_queue_rq`, `ubd_submit_request`, `ubd_map_req`, `cowify_req`, `ubd_intr`, and the helper-thread functions `do_io` and `io_thread`.

## Control flow
Boot or mconsole configuration stores per-device file names and flags, `ubd_add` probes size and opens the image (and optional COW backing pair), then registers a blk-mq disk. Runtime requests are translated into `io_thread_req` structures and sent over a pipe to the helper thread; completions return pointer batches over the same channel and are ended from `ubd_intr`. When COW is active, write or read requests are split according to the bitmap, and bitmap words are updated lazily as writes land in the overlay.

## Dependencies
Depends on `cow_user.c` through `cow.h`, on `ubd_user.c` for helper-thread bootstrap, on `mconsole_kern.h` for runtime config/remove, and on block-layer/platform-device infrastructure.

## Integration points
This is the storage subsystem for UML and a major consumer of the mconsole control plane. It is also where host file semantics meet Linux block requests.

## Risks
This file has two very different domains: kernel blk-mq code and non-kernel helper-thread code below the explicit warning banner. COW compatibility, request batching, partial-read handling on the IPC pipe, and the split between backing and overlay fds are all high-risk areas.

## Test/build signals
Signals are successful `ubd=` parsing, block-device registration as `ubd[a-p]`, correct read/write/flush/discard behavior, persistence of COW images, and runtime `mconsole config/remove ubd...` support.
