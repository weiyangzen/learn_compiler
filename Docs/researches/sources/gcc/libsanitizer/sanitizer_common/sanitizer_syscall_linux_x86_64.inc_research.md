# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_syscall_linux_x86_64.inc

## Purpose
This file provides raw Linux syscall wrappers for x86_64 using inline assembly and C++ templates instead of libc.

## Important APIs/Data Structures
- `SYSCALL(name)` macro to `__NR_name`.
- `internal_syscall` overload set implemented as function templates for 0 through 6 arguments.
- `internal_iserror(...)` for Linux kernel-style error decoding.

## Control Flow
- The syscall number is placed in `rax` and arguments are marshaled into the Linux x86_64 syscall ABI registers: `rdi`, `rsi`, `rdx`, then manually into `r10`, `r8`, and `r9` for arguments 4 through 6.
- Each overload executes the `syscall` instruction and returns `rax`.
- `internal_iserror` recognizes the raw negative errno range and writes the negated code through the out parameter.

## Dependencies
- x86_64 inline assembly support.
- Linux syscall constants and sanitizer integer typedefs.

## Integration Points
- Provides the common `internal_syscall` contract expected by low-level sanitizer runtime code on x86_64 Linux.
- Unlike the macro-dispatched overload sets in other architecture files, this one uses templates, but callers see the same interface.

## Risks
- x86_64 requires moving later arguments into `r10`, `r8`, and `r9`; any mistake in those `mov` sequences would only show up on 4+ argument syscalls.
- Callers must not treat these wrappers like libc calls because errno is not set automatically.

## Test/Build Signals
- The register choreography for arguments 4 through 6 is the key architecture-specific signal.
- The file’s compactness suggests confidence comes from broad sanitizer runtime usage on x86_64 rather than dedicated fine-grained tests.
