# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/syscall_wrappers/mprotect.h

## Purpose
Wraps the FreeBSD `mprotect` syscall.

## Important APIs/Data Structures
The API is `freebsd_syscalls::mprotect(void *addr, size_t size, int prot)` returning `ErrorOr<int>`.

## Control Flow
It casts the address to long, calls `SYS_mprotect`, and converts carry-flag errors into `Error`.

## Dependencies
It depends on `size_t`, FreeBSD syscall support, common/config macros, `ErrorOr`, and syscall numbers.

## Integration Points
Memory-management support can use this wrapper to change mapping protections.

## Risks
The address and size must be page-aligned as required by the kernel; the wrapper does no validation.

## Test/Build Signals
Tests should protect a valid mapping and verify invalid address or alignment failures.
