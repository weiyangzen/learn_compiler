# Research: sources/linux/tools/arch/x86/include/uapi/asm/unistd_64.h

## Purpose
`unistd_64.h` provides selected x86_64 syscall numbers for tools that need stable `__NR_*` definitions without the full generated syscall header.

## Important APIs/Data Structures
- Defines guarded syscall numbers for `fork`, `execve`, `getppid`, `getpgid`, `capget`, `gettid`, `futex`, `perf_event_open`, `setns`, `getcpu`, and `seccomp`.
- Each definition is conditional so preexisting definitions are preserved.

## Control Flow
There is no runtime control flow. Macro guards determine whether each syscall number is supplied.

## Dependencies
- Standalone header with no includes.
- Values must match the Linux x86_64 syscall table.

## Integration Points
- Included by `unistd.h` for normal non-kernel x86_64 builds.
- Tool code can use these constants in raw syscall wrappers, probes, or seccomp-related logic.
- Compatible with environments where libc or generated headers already define the same macros.

## Risks
- Wrong syscall values produce incorrect kernel entry behavior.
- The header is partial and should not be treated as a complete syscall list.
- Non-overriding guards can conceal conflicts introduced by include order.

## Test/Build Signals
- Compile tests should verify representative constants resolve under x86_64.
- ABI checks should compare values to the generated x86_64 syscall table.
- Runtime tests can exercise harmless syscalls through raw `syscall()` if needed.
