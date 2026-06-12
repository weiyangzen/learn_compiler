# Research: sources/linux/io_uring/statx.h

## Purpose
Declares io_uring statx operation hooks.

## Important APIs/Data Structures
Exports `io_statx_prep`, `io_statx`, and `io_statx_cleanup`. No local structures are defined.

## Control Flow
The declared flow is prep to capture path/statx arguments, issue to call VFS statx, and cleanup to release delayed filename state.

## Dependencies
Relies on core io_uring request and SQE types.

## Integration Points
Used by opcode dispatch and cleanup registration for statx.

## Risks
Missing cleanup wiring would leak delayed filename resources. Signature changes would break operation tables.

## Test/Build Signals
Build confirms prototype consistency. Runtime signal is successful statx through io_uring plus cleanup on canceled requests.
