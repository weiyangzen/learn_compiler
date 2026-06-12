# Research: sources/linux/io_uring/sync.h

## Purpose
Declares io_uring sync and fallocate operation hooks.

## Important APIs/Data Structures
Exports prep/issue pairs for sync-file-range, fsync, and fallocate. No data structures are defined in the header.

## Control Flow
Dispatch uses prep functions for SQE validation and argument capture, then issue functions execute blocking VFS operations from an async-capable context.

## Dependencies
Relies on core io_uring request/SQE types and VFS file state supplied by request setup.

## Integration Points
Used by operation definition tables and build units that map opcodes to handlers.

## Risks
Prototype mismatch breaks dispatch. Missing async forcing in implementation would make these blocking operations unsafe in nonblocking issue paths.

## Test/Build Signals
Build signal is successful opcode-table linkage. Runtime signals include io_uring fsync, sync_file_range, and fallocate tests.
