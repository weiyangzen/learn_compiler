# Research: sources/llvm-project/flang-rt/include/flang-rt/runtime/file.h

## Purpose

`file.h` declares raw external file I/O wrappers used by Fortran runtime units. It abstracts opening, closing, positioning, synchronous reads/writes, truncation, asynchronous transfers, and file-property queries.

## Important APIs/Data Structures

- Enums `OpenStatus`, `CloseStatus`, `Position`, and `Action` model Fortran OPEN/CLOSE modes.
- `OpenFile` stores file descriptor, path, access permissions, positioning/asynchronous capabilities, terminal/text-file flags, known size, current position, and pending async operations.
- Public methods include `Open`, `Predefine`, `Close`, `Read`, `Write`, `Truncate`, async read/write/wait APIs, and `InquirePosition`.
- Utility functions include `IsATerminal`, `IsExtant`, `MayRead`, `MayWrite`, `MayReadAndWrite`, and `SizeInBytes`.

## Control Flow

An external unit sets a path and calls `Open` with status/action/position. Read and write operations seek as needed, update position, and report errors through `IoErrorHandler`. Async operations allocate pending IDs and later resolve through `Wait` or `WaitAll`. Close applies keep/delete policy and releases the descriptor.

## Dependencies

It depends on I/O error handling, runtime memory ownership, optional support, C integer types, and platform-specific implementation code for file descriptors and asynchronous behavior.

## Integration Points

External file units use `OpenFile` as their raw storage layer. Higher-level formatted, unformatted, stream, direct, and sequential I/O build on these methods through buffering and connection state.

## Risks

Platform differences in text mode, terminal detection, seekability, EINTR/EAGAIN handling, and delete-on-close behavior are significant. Async pending state must be resolved before close or statement completion.

## Test/Build Signals

Tests should exercise status/action combinations, scratch/delete close behavior, append/rewind/as-is positions, partial reads at EOF, truncation, terminal inquiry, Windows text translation, and async wait semantics.
