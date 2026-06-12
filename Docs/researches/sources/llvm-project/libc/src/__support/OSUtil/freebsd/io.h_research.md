# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/io.h

## Purpose
Provides FreeBSD `write_to_stderr` through the FreeBSD write syscall wrapper.

## Important APIs/Data Structures
The API is inline `write_to_stderr(cpp::string_view msg)`.

## Control Flow
The function calls `freebsd_syscalls::write` with fd 2, message pointer, and message size; it ignores the returned `ErrorOr`.

## Dependencies
It depends on `cpp::string_view`, FreeBSD `write.h`, and config macros.

## Integration Points
OSUtil `io.h` selects this file on FreeBSD for diagnostics and assertions.

## Risks
Short writes and errors are ignored. The wrapper must be available and syscall ABI-correct.

## Test/Build Signals
Tests should capture stderr output and include error-path smoke tests where write returns an error.
