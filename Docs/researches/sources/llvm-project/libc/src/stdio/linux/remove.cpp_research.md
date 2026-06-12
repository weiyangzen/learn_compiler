# Research: sources/llvm-project/libc/src/stdio/linux/remove.cpp

## Purpose
This Linux stdio implementation removes a file or directory using Linux `unlinkat` syscalls.

## Important APIs/Data Structures
- Exports or declares the Linux-specific `remove` entrypoint or stream symbol.
- Calls `SYS_unlinkat` first as a file, retries with `AT_REMOVEDIR` on `EISDIR`, and maps negative errno returns.
- Uses Linux platform support from `src/__support` rather than generic fallback behavior.

## Control Flow
It attempts file unlink, optionally directory unlink, returns zero on nonnegative syscall result, otherwise sets `libc_errno` and returns `-1`.

## Dependencies
It depends on the matching public stdio header, Linux file or syscall support, errno support for failing operations, FILE type headers for stream definitions, and libc configuration macros.

## Integration Points
The top-level stdio build aliases Linux-owned entrypoints such as `remove`, `rename`, and `fdopen` to this directory. Generic stdio functions use the Linux standard streams in full builds.

## Risks
Behavior follows Linux syscall semantics and can differ from other targets. Overlay stream declarations must match host symbols; the stdin/stdout overlay branches should be reviewed for copy/paste symbol correctness.

## Test/Build Signals
Tests should cover Linux success and error cases for `remove`, errno propagation, standard descriptor behavior for streams, and overlay versus full-build linkage.
