# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/io.h

## Purpose
This header provides a minimal Linux stderr output helper for support code that cannot depend on higher-level stdio.

## Important APIs/Data Structures
Important API is `write_to_stderr(cpp::string_view msg)`, which uses `SYS_write` and file descriptor `2`.

## Control Flow
Control flow is a single raw syscall invocation through `syscall_impl<long>`; the return value is deliberately ignored because this is emergency/diagnostic output.

## Dependencies
Dependencies are visible through includes: libc support headers "src/__support/CPP/string_view.h", "src/__support/macros/config.h"; system/compiler headers <sys/syscall.h> // For syscall numbers..

## Integration Points
Integration point is low-level libc support code needing diagnostic output before normal I/O abstractions are available.

## Risks
Risks: partial writes and syscall failures are ignored; this helper assumes Linux file descriptor semantics and should not be reused for buffered or user-visible I/O.

## Test/Build Signals
Build signal is successful inclusion in the relevant support target and focused unit coverage of the public helpers exposed by the header.
