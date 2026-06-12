# Research: sources/linux/io_uring/cmd_net.c

## Purpose
`cmd_net.c` implements socket-specific `IORING_OP_URING_CMD` operations for ioctl-like queue sizes, socket options, transmit timestamps, and socket names.

## Important APIs/Data Structures
The exported entry point is `io_uring_cmd_sock()`. Helpers include `io_uring_cmd_get_sock_ioctl()`, `io_uring_cmd_getsockopt()`, `io_uring_cmd_setsockopt()`, `io_uring_cmd_timestamp()`, and `io_uring_cmd_getsockname()`. Timestamp completions use a pair of CQEs interpreted as `struct io_timespec`.

## Control Flow
`io_uring_cmd_sock()` dispatches by `cmd->cmd_op`. Getsockopt/setsockopt read SQE option fields and call socket helpers. Timestamp mode requires CQE32, arms multishot polling for `EPOLLERR`, drains eligible timestamp SKBs from the error queue, posts multishot CQE32 completions, and requeues unprocessed SKBs. Getsockname validates reserved fields and delegates to `do_getsockname()`.

## Dependencies
The file depends on socket internals, errqueue/timestamp helpers, io_uring command helpers, CQE32 support, and network UAPI operation constants.

## Integration Points
Socket file uring-cmd handling routes here and exports `io_uring_cmd_sock` for socket code. Poll multishot and command completion helpers come from io_uring core.

## Risks
Timestamp handling must preserve SKB queue ordering and locking while avoiding payload SKBs. CQE32 is mandatory because timestamp data spans two CQE slots. User pointer fields for socket options and names must be validated through existing socket helpers.

## Test/Build Signals
Network-enabled builds include this object. Runtime tests should cover each socket command, CQE32 enforcement for TX timestamps, multishot timestamp delivery, and unsupported protocol ioctl behavior.
