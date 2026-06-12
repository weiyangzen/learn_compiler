# Research: sources/linux/io_uring/nop.h

## Purpose
This header declares the prep and issue hooks for the io_uring NOP opcode.

## Important APIs/Data Structures
The exposed APIs are `io_nop_prep()` and `io_nop()`. The request-local command data is private to `nop.c`.

## Control Flow
`opdef.c` calls `io_nop_prep()` during SQE initialization and `io_nop()` during issue. Core completion handling then processes the returned `IOU_COMPLETE` or skip-complete status.

## Dependencies
It depends on `io_kiocb` and `io_uring_sqe` declarations supplied by included core headers in users of this header.

## Integration Points
This is the declaration bridge between the opcode table and the NOP implementation.

## Risks
The header has minimal risk; mismatched signatures would break opcode table initialization.

## Test/Build Signals
Build linkage through `opdef.c` is the primary signal. Runtime behavior is covered by NOP submission tests using immediate, task-work, resource-lookup, and CQE32 modes.
