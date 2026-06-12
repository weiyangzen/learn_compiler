# Research: sources/linux/arch/um/os-Linux/process.c

## Purpose
- Wraps host process, memory-mapping, futex, and signal operations used by UML runtime code.

## Important APIs/Data Structures
- Relevant macros or build constants: `MADV_REMOVE`.

## Control Flow
- The process helpers wrap host kill/reap/getpid paths, while the memory helpers centralize `mmap`, `mprotect`, `munmap`, and `madvise` error handling for UML callers.
- `os_futex_wait()` and `os_futex_wake()` expose raw futex operations needed by SKAS synchronization and helper communication.

## Dependencies
- Direct includes reference: `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `<errno.h>`, `<signal.h>`, `<fcntl.h>`, `<limits.h>`, `<linux/futex.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Ptrace ABI assumptions are brittle across host architectures and kernel versions; a small register-layout mismatch can break startup or syscall handling.
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.
- Address-space synchronization bugs can leak stale mappings or turn host errors into guest memory corruption.

## Test/Build Signals
- The file is 211 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
