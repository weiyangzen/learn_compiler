# Research: sources/linux/drivers/scsi/scsi_bsg.c

## Purpose

This file connects SCSI devices to the block SCSI generic (BSG) passthrough interface. It supports synchronous `sg_io_v4` requests and asynchronous io_uring command requests by validating user commands, allocating SCSI block requests, mapping optional user data buffers, executing requests, and returning status, residuals, and sense data.

## Important APIs/Data Structures

- `struct scsi_bsg_uring_cmd_pdu`: per-io_uring command state stored in `io_uring_cmd.pdu`, holding mapped `bio`, allocated `request`, and user response address.
- `scsi_bsg_uring_task_cb()`: task-work completion callback that unmaps buffers, copies sense data, builds `res2`, frees the request, and completes the io_uring command.
- `scsi_bsg_uring_cmd_done()`: block request end-io hook that schedules task work.
- `scsi_bsg_map_user_buffer()`: maps fixed or normal io_uring user buffers into the block request.
- `scsi_bsg_uring_cmd()`: validates and submits io_uring BSG SCSI commands.
- `scsi_bsg_sg_io_fn()`: handles traditional `sg_io_v4` BSG SCSI command execution.
- `scsi_bsg_register_queue()`: registers a SCSI device request queue with BSG using both handlers.

## Control Flow

For io_uring, `scsi_bsg_uring_cmd()` validates protocol/subprotocol, CDB presence, unsupported bidi/iovec modes, and permissions. It allocates a SCSI request with direction based on dout/din length, copies the CDB from userspace, sets sense length and timeout, maps a single user data buffer if present, stores PDU state, installs an end-io callback, and submits with `blk_execute_rq_nowait()`. Completion schedules `scsi_bsg_uring_task_cb()`, which runs in task context for user copies and final io_uring completion.

For `sg_io_v4`, `scsi_bsg_sg_io_fn()` performs similar validation and request allocation, maps dout or din data, runs `blk_execute_rq()` synchronously with queue placement based on flags, fills status/info/response/residual fields, unmaps the user buffer, frees the request, and returns an errno-style result.

## Dependencies

The file depends on BSG APIs, io_uring command APIs, SCSI command/allocation helpers, SCSI ioctl permission checks, block request mapping/execution APIs, userspace copy helpers, and SCSI status/result macros.

## Integration Points

- `scsi_bsg_register_queue()` is the exported registration point used by SCSI device setup to expose BSG passthrough on a device queue.
- The block layer executes allocated requests and calls completion hooks.
- io_uring integrates through SQE128 command parsing, fixed-buffer import, task work, and `io_uring_cmd_done32()`.
- Userspace ABI integration includes `struct bsg_uring_cmd`, `struct sg_io_v4`, and `bsg_scsi_res2_build()`.
- Permission policy is delegated to `scsi_cmd_allowed()`, using `open_for_write`.

## Risks

- Bidirectional transfers and iovec counts are explicitly unsupported; callers expecting older bidi behavior receive `-EOPNOTSUPP`.
- Userspace pointer handling depends on correct 64-bit address conversion through `uptr64()`.
- io_uring completion must run task work for `copy_to_user()` and request cleanup; missing task work would leak requests or buffers.
- Sense length is clamped, but incorrect response pointers can still fail completion with `-EFAULT`.
- Request lifetime spans asynchronous block completion, so PDU state must remain valid until `io_uring_cmd_done32()`.
- Mapping fixed and non-fixed buffers takes different paths and must preserve direction semantics.

## Test/Build Signals

- Build signals include `static_assert` that the PDU fits in `io_uring_cmd.pdu` and successful linkage against BSG/io_uring/block/SCSI helpers.
- Runtime tests should cover legal read and write passthrough CDBs, permission rejection, missing CDB rejection, unsupported bidi/iovec rejection, sense-data copyout, residual reporting, timeout propagation, and NOWAIT io_uring submission behavior.
- Cleanup tests should verify mapped user buffers are unmapped and requests freed on success, error, and completion paths.
