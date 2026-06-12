# Research: sources/llvm-project/libc/src/stdio/linux/fdopen.cpp

## Purpose
This Linux stdio implementation creates an LLVM libc stream from an existing Linux file descriptor.

## Important APIs/Data Structures
- Exports or declares the Linux-specific `fdopen` entrypoint or stream symbol.
- Calls `create_file_from_fd(fd, mode)`, sets `libc_errno` on error, and returns the internal file as `FILE *`.
- Uses Linux platform support from `src/__support` rather than generic fallback behavior.

## Control Flow
It delegates descriptor validation and mode parsing, maps failures to null, and returns the stream on success.

## Dependencies
It depends on the matching public stdio header, Linux file or syscall support, errno support for failing operations, FILE type headers for stream definitions, and libc configuration macros.

## Integration Points
The top-level stdio build aliases Linux-owned entrypoints such as `remove`, `rename`, and `fdopen` to this directory. Generic stdio functions use the Linux standard streams in full builds.

## Risks
Behavior follows Linux syscall semantics and can differ from other targets. Overlay stream declarations must match host symbols; the stdin/stdout overlay branches should be reviewed for copy/paste symbol correctness.

## Test/Build Signals
Tests should cover Linux success and error cases for `fdopen`, errno propagation, standard descriptor behavior for streams, and overlay versus full-build linkage.
