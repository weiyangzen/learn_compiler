# Research: sources/linux/io_uring/nop.c

## Purpose
This file implements `IORING_OP_NOP`, including test-oriented extensions for injected results, file lookup, fixed-buffer lookup, task-work completion, and 32-byte CQE payloads.

## Important APIs/Data Structures
The local `io_nop` command payload stores optional file, injected result, fd, flags, and two extra CQE fields. Exported functions are `io_nop_prep()` and `io_nop()`. Valid flags include result injection, fixed file, fixed buffer, normal file, task-work completion, and CQE32.

## Control Flow
Prep validates `nop_flags`, captures injected result and optional fd/buffer index, and verifies CQE32 support before copying extra data. Issue optionally resolves a normal or fixed file, optionally finds a fixed buffer node, marks failures, writes either normal or 32-byte results, and either completes immediately or queues task_work and returns skip-complete.

## Dependencies
It depends on core request/file helpers in `io_uring.h`, fixed resource lookup in `rsrc.h`, UAPI NOP flags, and `nop.h`.

## Integration Points
`opdef.c` registers NOP as audit-skipped and iopoll-capable. It is useful for exercising CQE paths, fixed resource lookup, task_work completion, and mixed/large CQE setups without real I/O.

## Risks
NOP is deceptively simple but touches resource refs and CQE formats. CQE32 must be rejected unless the ring supports CQE32 or mixed CQE mode. File and buffer lookup failures must set request failure state while still completing in a predictable way.

## Test/Build Signals
Signals include injected completion results, `-EBADF` for invalid files, `-EFAULT` for invalid fixed buffers, task-work based completion with `IORING_NOP_TW`, and 32-byte CQE extra fields on compatible rings.
