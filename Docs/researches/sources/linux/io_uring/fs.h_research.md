# Research: sources/linux/io_uring/fs.h

## Purpose
`fs.h` declares io_uring filesystem operation handlers and cleanup callbacks.

## Important APIs/Data Structures
It declares prep, issue, and cleanup functions for renameat, unlinkat, mkdirat, symlinkat, and linkat. Symlink has prep/issue declarations, while shared link cleanup handles both symlink and hardlink path storage.

## Control Flow
The header has no executable flow. io_uring operation tables call prep/issue functions and cleanup callbacks as needed.

## Dependencies
It assumes `struct io_kiocb` and `struct io_uring_sqe` are available to including code.

## Integration Points
`fs.c` implements the declarations; opcode definitions wire them to io_uring SQE opcodes.

## Risks
Cleanup declarations must match the storage layout used by prep functions. Missing cleanup wiring would leak delayed filenames.

## Test/Build Signals
Builds validate prototype matching. Runtime filesystem operation tests validate cleanup and results.
