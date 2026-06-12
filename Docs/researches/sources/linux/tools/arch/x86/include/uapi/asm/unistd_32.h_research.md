# Research: sources/linux/tools/arch/x86/include/uapi/asm/unistd_32.h

## Purpose
`unistd_32.h` provides selected i386 syscall numbers for tools that need stable `__NR_*` definitions without the full generated syscall header.

## Important APIs/Data Structures
- Defines guarded syscall numbers for `fork`, `execve`, `getppid`, `getpgid`, `capget`, `gettid`, `futex`, `getcpu`, `perf_event_open`, `setns`, and `seccomp`.
- Each macro is wrapped in `#ifndef` to avoid overriding an existing definition.

## Control Flow
There is no runtime control flow. The preprocessor conditionally supplies missing syscall constants.

## Dependencies
- Standalone header with no includes.
- Values must match the Linux i386 syscall table.

## Integration Points
- Included by `unistd.h` when `__i386__` is set for non-kernel builds.
- Tool code can compile syscall wrappers or filters using these selected numbers.
- Guarding permits coexistence with fuller libc or kernel-generated headers.

## Risks
- Incorrect numbers cause calls or seccomp filters to target the wrong syscall.
- This is intentionally partial; consumers needing other syscalls must include a fuller header.
- Silent non-override behavior can hide mismatches if an earlier include defines a different value.

## Test/Build Signals
- Compile tests should verify all listed `__NR_*` macros exist for i386 tool builds.
- ABI checks should compare values against the generated i386 syscall table.
- Runtime tests can invoke harmless syscalls such as `getppid` or `gettid` through the constants.
