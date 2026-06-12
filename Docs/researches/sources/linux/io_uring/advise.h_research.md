# Research: sources/linux/io_uring/advise.h

## Purpose
`advise.h` declares io_uring advisory operation prep and issue functions for use by operation dispatch tables.

## Important APIs/Data Structures
It exposes `io_madvise_prep()`, `io_madvise()`, `io_fadvise_prep()`, and `io_fadvise()`. There are no types or inline helpers in this header.

## Control Flow
The header has no control flow. Including code calls the prep functions while initializing requests and the issue functions while executing them.

## Dependencies
It assumes `struct io_kiocb` and `struct io_uring_sqe` are visible to the including file.

## Integration Points
`advise.c` implements these declarations, and io_uring opcode definition code references them for advisory SQE handling.

## Risks
Prototype drift between this header and `advise.c` would break operation dispatch builds. Since there are no config stubs here, the object must be compiled whenever declarations are referenced.

## Test/Build Signals
Successful compilation of io_uring operation tables and `advise.c` validates the interface.
