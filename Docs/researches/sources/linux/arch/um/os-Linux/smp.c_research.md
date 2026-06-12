# Research: sources/linux/arch/um/os-Linux/smp.c

## Purpose
- Implements the host-thread side of UML SMP, including CPU thread creation and signal-based IPI delivery.

## Important APIs/Data Structures
- The file is mostly structural; its main data is section layout or object-list metadata rather than callable APIs.

## Control Flow
- `os_start_cpu_thread()` spawns one host pthread per UML CPU, each entering `cpu_thread()` and then `start_secondary()` through the shared bootstrap glue.
- `os_send_ipi()` uses `pthread_kill()` with the private `IPI_SIGNAL`, and the signal handler feeds the queued vector back into UML.

## Dependencies
- Direct includes reference: `<errno.h>`, `<pthread.h>`, `<signal.h>`, `<kern_util.h>`, `<um_malloc.h>`, `<init.h>`, `<os.h>`, `<smp.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- The file is 148 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
