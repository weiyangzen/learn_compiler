# Research: sources/linux/arch/um/os-Linux/helper.c

## Purpose
- Starts helper processes and helper threads, including signal cleanup and child wait logic.

## Important APIs/Data Structures
- The file is mostly structural; its main data is section layout or object-list metadata rather than callable APIs.

## Control Flow
- `run_helper()` clones a child with optional pre-exec callback work, rethreads signal and fd state, and then `exec`s the requested program.
- `os_run_helper_thread()` and `os_kill_helper_thread()` manage the long-lived helper-thread pattern used by SIGIO workarounds and other host adapters.

## Dependencies
- Direct includes reference: `<stdlib.h>`, `<string.h>`, `<unistd.h>`, `<errno.h>`, `<sched.h>`, `<pthread.h>`, `<linux/limits.h>`, `<sys/socket.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- The file is 236 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
