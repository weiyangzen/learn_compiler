# Research: sources/linux/tools/include/uapi/linux/io_uring.h

## Purpose

`io_uring.h` defines the full userspace ABI for io_uring setup, submission queue entries, completion queue entries, ring mmap offsets, setup/enter/register flags, operation opcodes, restrictions, registered resources, provided buffers, and socket uring commands.

## Important APIs and Data Structures

Core structures include `io_uring_sqe`, `io_uring_cqe`, `io_sqring_offsets`, `io_cqring_offsets`, `io_uring_params`, resource registration/update structs, `io_uring_probe`, `io_uring_restriction`, `io_uring_buf`, `io_uring_buf_ring`, `io_uring_buf_reg`, `io_uring_getevents_arg`, `io_uring_sync_cancel_reg`, `io_uring_file_index_range`, and `io_uring_recvmsg_out`. Important enums and macros cover `IORING_OP_*`, `IOSQE_*`, `IORING_SETUP_*`, `IORING_ENTER_*`, `IORING_REGISTER_*`, `IORING_CQE_F_*`, timeout, poll, cancel, recv/send, msg-ring, and provided-buffer flags.

## Control Flow

Userspace calls setup with `io_uring_params`, mmaps SQ/CQ/SQE regions using exported offsets, writes SQEs, advances the SQ tail, enters the kernel for submission and optionally completion wait, then consumes CQEs. Registration operations extend the flow with fixed files, buffers, personalities, restrictions, and provided buffer rings.

## Dependencies

The header includes `<linux/fs.h>`, `<linux/types.h>`, and usually `<linux/time_types.h>`. It is shared with liburing and has a skip macro for unavailable time headers.

## Integration Points

It integrates asynchronous filesystem, networking, futex, xattr, splice, open/close, timeout, poll, and uring command paths with userspace ring management.

## Risks

Unions reuse fields per opcode, so tooling must understand opcode-specific interpretation. Ring sizes, mmap offsets, 128-byte SQEs, 32-byte CQEs, memory ordering, and registered ring file descriptors require careful compatibility handling.

## Test and Build Signals

Signals include liburing builds, opcode probe results, setup across flag combinations, SQ/CQ mmap validation, multishot and linked request tests, resource registration round trips, and completion flag interpretation checks.
