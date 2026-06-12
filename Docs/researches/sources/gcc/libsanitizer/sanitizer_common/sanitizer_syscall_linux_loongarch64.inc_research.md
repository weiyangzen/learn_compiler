# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_syscall_linux_loongarch64.inc

## Purpose
This file implements raw Linux syscalls for LoongArch64 and documents the kernel ABI assumptions the sanitizer runtime depends on.

## Important APIs/Data Structures
- `SYSCALL(name)` macro to `__NR_name`.
- `INTERNAL_SYSCALL_CLOBBERS`: captures the caller-saved LoongArch temporaries clobbered by the syscall instruction.
- `__internal_syscall(...)` overloads for 0 through 7 arguments.
- `internal_syscall(...)` variadic front end.
- `internal_iserror(...)`: Linux negative-return decoder.

## Control Flow
- The syscall number is placed in `$a7`, arguments in `$a0` through `$a6`, and `syscall 0` is issued.
- Each overload returns the final value from `$a0`.
- The 7-argument overload exists because the ABI comment and overload set support passing through `$a6`, unlike some other architectures in this group.
- Error handling matches Linux raw syscall convention rather than libc convention.

## Dependencies
- Relies on compiler support for LoongArch local register variables and inline assembly.
- Depends on Linux syscall number macros and sanitizer integral typedefs.

## Integration Points
- Used by sanitizer internals on LoongArch64 to issue syscalls safely in low-level contexts.
- Shares naming and macro-dispatch conventions with the other architecture-specific syscall includes.

## Risks
- This file embeds ABI documentation in comments because the port is relatively new; if the kernel ABI or compiler expectations differ, failures would be subtle and platform-wide.
- The explicit clobber set must remain accurate or the compiler may preserve values incorrectly around the inline assembly.

## Test/Build Signals
- The ABI commentary is itself a maintenance signal showing that this port required careful bring-up.
- Successful compilation and runtime smoke tests on LoongArch64 are the main confidence indicators, especially for the 7-argument path.
