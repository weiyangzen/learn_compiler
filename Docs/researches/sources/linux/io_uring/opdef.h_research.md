# Research: sources/linux/io_uring/opdef.h

## Purpose
This header defines the opcode-dispatch metadata structures used by the io_uring core and declares the global opcode tables.

## Important APIs/Data Structures
`struct io_issue_def` describes hot-path behavior: file requirement, plugging, ioprio/iopoll support, buffer selection, workqueue hashing/unbound behavior, poll direction, audit skipping, vector awareness, 128-byte SQE use, async data size, BPF filter payload size, and prep/issue/filter callbacks. `struct io_cold_def` contains opcode names plus optional SQE copy, cleanup, and fail callbacks. It declares `io_issue_defs[]`, `io_cold_defs[]`, `io_uring_op_supported()`, and `io_uring_optable_init()`.

## Control Flow
The core indexes these arrays by `req->opcode`. Prep-time code uses `io_issue_def` to validate SQE features and allocate async state; issue-time code calls `issue`; slow cleanup and failure paths use `io_cold_def`.

## Dependencies
The header assumes `io_kiocb`, `io_uring_sqe`, and optional `io_uring_bpf_ctx` consumers. It is included by the core and operation implementations that need opcode metadata.

## Integration Points
It is the contract between `opdef.c` and `io_uring.c`, and indirectly between every opcode implementation and the request engine.

## Risks
Bitfield semantics must remain synchronized with core validation in `io_init_req()` and async work preparation. Changing structure layout can affect compile-time assumptions and cache behavior in the dispatch path.

## Test/Build Signals
Build signals include all table initializers compiling against this layout. Runtime signals are opcode validation, feature probing, BPF filter population, and cleanup/fail callback dispatch.
