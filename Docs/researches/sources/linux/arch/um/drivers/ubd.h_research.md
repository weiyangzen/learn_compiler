# Research: sources/linux/arch/um/drivers/ubd.h

## Purpose
Shared declarations for the UML block-device I/O helper thread.

## Important APIs/data structures
Declares `start_io_thread`, `io_thread`, `ubd_read_poll`, `ubd_write_poll`, `kernel_fd`, and the batching constant `UBD_REQ_BUFFER_SIZE`.

## Control flow
Kernel-side UBD logic starts the helper thread through this interface and uses the poll helpers to coordinate request/result IPC.

## Dependencies
Implemented partly by `ubd_user.c` and partly by the helper-thread section of `ubd_kern.c`.

## Integration points
This header is the boundary between blk-mq request submission and the host-side/asynchronous I/O engine.

## Risks
IPC protocol coupling is implicit; constant or ownership changes here affect both ends immediately.

## Test/build signals
Signals are successful helper-thread startup and request batching without partial-read corruption.
