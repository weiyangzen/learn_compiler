# Research: sources/linux/io_uring/opdef.c

## Purpose
This file defines the io_uring opcode table. It maps every UAPI opcode to issue/prep functions, capability flags, async-data sizes, BPF filter metadata, cleanup hooks, failure hooks, SQE copy hooks, and human-readable names.

## Important APIs/Data Structures
The main exported arrays are `io_issue_defs[]` and `io_cold_defs[]`. `io_issue_def` controls hot-path dispatch flags such as needs-file, plug, ioprio, iopoll, buffer-select, regular-file hashing, poll direction, vectored mode, 128-byte SQE use, async size, and handler pointers. `io_cold_def` stores names and slow-path cleanup/fail hooks. Exported functions include `io_uring_op_supported()` and `io_uring_optable_init()`; `io_uring_get_opcode()` is also defined here.

## Control Flow
Core request initialization indexes `io_issue_defs` by SQE opcode to validate features and call `prep`. Issue later calls the corresponding `issue` function. Cleanup/failure paths index `io_cold_defs` to free per-op state or adjust failed completions. Initialization checks table sizes against `IORING_OP_LAST`, verifies every opcode has a prep function, every supported opcode has an issue function, and every cold entry has a name.

## Dependencies
This file includes nearly every operation header: xattr, nop, fs, splice, sync, advise, open/close, uring_cmd, epoll, statx, net, msg_ring, timeout, poll, cancel, rw, waitid, futex, truncate, and zcrx, plus core refs/tctx/sqpoll/fdinfo/kbuf/rsrc headers.

## Integration Points
`io_uring.c` uses this table for all prep/issue/cleanup/fail dispatch. Feature probes and restrictions use `io_uring_op_supported()`. Build configuration gates unsupported operations with `io_eopnotsupp_prep`, notably networking-dependent entries.

## Risks
Table entries are ABI-critical. A wrong flag can allow invalid SQE fields, miss file assignment, break iopoll, omit cleanup, or incorrectly route workqueue hashing. Adding opcodes requires updating both arrays and preserving `IORING_OP_LAST` ordering. Unsupported config paths must fail during prep without exposing null issue handlers.

## Test/Build Signals
Strong build signals come from `BUILD_BUG_ON()` table size checks and `io_uring_optable_init()` BUG/WARN validation. Runtime signals include opcode support probes, per-op prep validation, cleanup/fail hook execution, and correct behavior across config combinations such as `CONFIG_NET`.
