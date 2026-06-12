# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/syscall_wrappers/close.h

## Purpose
Wraps the FreeBSD `close` syscall in an `ErrorOr<int>` helper.

## Important APIs/Data Structures
The API is `freebsd_syscalls::close(int fd)`.

## Control Flow
It calls `syscall_impl(SYS_close, fd)`, returns `Error(value)` when `is_error` is set, otherwise returns the integer syscall result.

## Dependencies
It depends on FreeBSD `syscall.h`, common support, `ErrorOr`, config macros, and syscall numbers.

## Integration Points
FreeBSD file and OS support can use this wrapper for fd cleanup with explicit error returns.

## Risks
The wrapper trusts `SyscallReturn::value` to already be an errno value on error, matching FreeBSD carry-flag ABI.

## Test/Build Signals
Tests should close valid and invalid fds and verify success and EBADF-like error propagation.
