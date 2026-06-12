# Research: sources/linux/io_uring/splice.h

## Purpose
Declares io_uring splice and tee operation hooks.

## Important APIs/Data Structures
Exports `io_tee_prep`, `io_tee`, `io_splice_cleanup`, `io_splice_prep`, and `io_splice`. No data structures are defined in this header.

## Control Flow
The declared lifecycle is prep, optional cleanup, and issue. Cleanup is needed when the implementation holds a fixed-file resource node for the input side.

## Dependencies
Relies on core io_uring request and SQE types declared elsewhere.

## Integration Points
Used by operation dispatch and cleanup tables for splice/tee opcodes.

## Risks
Forgetting to wire `io_splice_cleanup` for fixed-fd splice requests can leak registered-resource refs. Prototype drift breaks op dispatch.

## Test/Build Signals
Build signal is successful dispatch linkage. Runtime signals are splice/tee operations with both normal and fixed input fds.
