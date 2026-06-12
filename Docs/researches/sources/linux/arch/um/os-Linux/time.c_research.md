# Research: sources/linux/arch/um/os-Linux/time.c

## Purpose
- Maps UML timer operations onto host timers, signalfd wakeups, and host monotonic/persistent clock reads.

## Important APIs/Data Structures
- Relevant macros or build constants: `sigev_notify_thread_id`.

## Control Flow
- `os_timer_create()` allocates per-CPU host timers, interval and one-shot helpers arm them, and `os_idle_sleep()` waits through signalfd-driven wake signals when the guest is idle.
- `os_nsecs()` and `os_persistent_clock_emulation()` provide host time reads for higher kernel layers.

## Dependencies
- Direct includes reference: `<stddef.h>`, `<unistd.h>`, `<errno.h>`, `<signal.h>`, `<time.h>`, `<sys/signalfd.h>`, `<sys/time.h>`, `<kern_util.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- The file is 157 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
