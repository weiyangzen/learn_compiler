# Research: sources/linux/include/linux/io_uring/cmd.h

## Purpose
This header defines the in-kernel `uring_cmd` interface used by drivers to implement custom io_uring commands. It provides the command container, SQE command extraction, private data storage, fixed-buffer import, completion, task-work handoff, cancelability, multishot buffer selection, and bvec registration hooks.

## Important APIs/Data Structures
`struct io_uring_cmd` stores the target `file`, SQE pointer, command opcode, flags, and a 32-byte inline private data area `pdu`. Internal flags include `IORING_URING_CMD_CANCELABLE` and `IORING_URING_CMD_REISSUE`. Macros `io_uring_sqe_cmd()` and `io_uring_sqe128_cmd()` validate command payload size at build time. `io_uring_cmd_to_pdu()` validates and casts driver private data. Completion helpers include `io_uring_cmd_done()` and `io_uring_cmd_done32()`.

## Control Flow
Drivers parse command payloads from the SQE, optionally import fixed buffers, and issue work. Completion flows through `__io_uring_cmd_done()` with the issue flags supplied by core io_uring. If completion must run in task context, drivers use `io_uring_cmd_complete_in_task()` or lazy task-work scheduling. Cancelable commands are marked with `io_uring_cmd_mark_cancelable()`. Multishot commands may select a provided buffer and post repeated CQEs.

## Dependencies
The header includes UAPI io_uring definitions, `io_uring_types.h`, and `linux/blk-mq.h`. It relies on core io_uring request conversion helpers, task-work function types, block `request`, and iterator types.

## Integration Points
Block, networking, and device drivers can expose custom io_uring operations through this interface. The bvec registration APIs bridge uring commands with block requests and registered kernel buffers.

## Risks
Drivers must not hard-code issue flags; the comments require using masks supplied by io_uring core. Private data larger than 32 bytes fails build-time checks. Misusing task-work lazy wake semantics can delay completions incorrectly. Disabled `CONFIG_IO_URING` stubs return `-EOPNOTSUPP` or no-op, so callers must handle unsupported configurations.

## Test/Build Signals
Build tests should cover command private data size checks and disabled io_uring stubs. Runtime tests should verify fixed-buffer import, normal and CQE32 completion, cancelation, blocking issue paths, multishot CQEs, and bvec register/unregister behavior.
