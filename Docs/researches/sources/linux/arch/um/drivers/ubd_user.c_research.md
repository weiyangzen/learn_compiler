# Research: sources/linux/arch/um/drivers/ubd_user.c

## Purpose
Host-side bootstrap for the UBD helper thread and its request-completion IPC pipe.

## Important APIs/data structures
Implements `start_io_thread`, `ubd_read_poll`, and `ubd_write_poll`, and owns the shared `kernel_pollfd` plus `kernel_fd` setup.

## Control flow
Startup creates a nonblocking pipe, stores one end as `kernel_fd`, spawns `io_thread`, and returns the write end to the kernel side. Later poll helpers wait for readability or writability on the shared pipe when batching requests or completions.

## Dependencies
Depends on `ubd.h`, `os.h`, and libc `poll`.

## Integration points
Used by `ubd_kern.c` during `ubd_driver_init` before blk requests start flowing.

## Risks
A failure here silently forces synchronous fallback, so degraded performance can mask startup problems. Nonblocking setup on both ends is also required for the batching logic in `ubd_kern.c`.

## Test/build signals
Signals are successful helper-thread creation, absence of pipe-setup errors, and healthy polling during I/O load.
