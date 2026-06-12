# Research: sources/linux/arch/um/os-Linux/signal.c

## Purpose
- Implements the host signal entry layer that funnels SIGIO, SIGALRM, SIGCHLD, faults, and wake signals into UML state machines.

## Important APIs/Data Structures
- Primary entry points: `deliver_alarm`.
- Notable file-scope state: `static int signals_blocked, signals_blocked_pending;`.
- Relevant macros or build constants: `SIGIO_BIT`, `SIGIO_MASK`, `SIGALRM_BIT`, `SIGALRM_MASK`, `SIGCHLD_BIT`, `SIGCHLD_MASK`.

## Control Flow
- Raw host signal handlers convert machine context into UML register state, set per-thread pending bits, and dispatch through the per-signal handler table.
- The public block/unblock helpers batch SIGIO/SIGALRM/SIGCHLD delivery and defer execution until UML is in a safe state again.

## Dependencies
- Direct includes reference: `<stdlib.h>`, `<stdarg.h>`, `<stdbool.h>`, `<errno.h>`, `<signal.h>`, `<string.h>`, `<strings.h>`, `<as-layout.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- Acts as the boundary between raw host signals and higher UML kernel signal/trap handlers.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- The file is 506 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
- Useful runtime probes center on `deliver_alarm`.
