# Research: sources/linux/io_uring/truncate.h

## Purpose
Declares io_uring ftruncate prep and issue hooks.

## Important APIs/Data Structures
Exports `io_ftruncate_prep` and `io_ftruncate`. No local structures are defined.

## Control Flow
Dispatch calls prep to validate and record length, then issue to invoke VFS truncate from an async-capable context.

## Dependencies
Relies on core io_uring request/SQE types.

## Integration Points
Used by operation tables for the ftruncate opcode.

## Risks
Prototype drift breaks opcode wiring. The implementation must continue forcing async because the header exposes no special nonblocking contract.

## Test/Build Signals
Build confirms declaration/definition consistency. Runtime signal is ftruncate through io_uring.
