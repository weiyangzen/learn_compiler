# Research: sources/linux/tools/include/io_uring/mini_liburing.h

## Purpose
Implements a compact userspace io_uring helper API for tools that need queue setup, submission, completion waiting, and selected SQE preparation without depending on full liburing.

## Important APIs/data structures
Ring structs `io_sq_ring`, `io_cq_ring`, `io_uring_sq`, `io_uring_cq`, `io_uring`; helpers `io_uring_queue_init*`, `io_uring_get_sqe`, `io_uring_submit`, `io_uring_wait_cqe`, `io_uring_queue_exit`, `io_uring_prep_cmd`, `io_uring_register_buffers`, `io_uring_prep_send`, `io_uring_prep_sendzc`, and `io_uring_cqe_seen`.

## Control flow
Setup calls the `io_uring_setup` syscall, maps SQ/CQ rings and SQEs, then stores ring metadata. Submission copies pending SQE indexes into the kernel SQ array unless `IORING_SETUP_NO_SQARRAY` is active, advances the tail with barriers, and enters the kernel. Completion waiting polls head/tail and calls `io_uring_enter` with `GETEVENTS` until a CQE is available.

## Dependencies
Includes Linux io_uring UAPI plus libc syscall, mmap, string, unistd, stdio, and uio headers; uses `errno`, `_NSIG`, and architecture barrier macros.

## Integration points
Provides minimal liburing-compatible surface for selftests or tools that construct send and command SQEs directly.

## Risks
Cleanup unmaps SQ resources and closes the fd but does not unmap the CQ ring in this local implementation. Error handling is simple and assumes kernel io_uring ABI offsets are valid.

## Test/build signals
Run io_uring smoke tests on kernels supporting the requested setup flags; build should verify syscall constants and UAPI structs are present.
