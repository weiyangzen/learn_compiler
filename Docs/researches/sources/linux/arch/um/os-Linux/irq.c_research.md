# Research: sources/linux/arch/um/os-Linux/irq.c

## Purpose
- Implements the epoll-backed host event demultiplexer used by UML IRQ delivery code.

## Important APIs/Data Structures
- Notable file-scope state: `static int epollfd = -1;`, `static struct epoll_event epoll_events[MAX_EPOLL_EVENTS];`.
- Relevant macros or build constants: `MAX_EPOLL_EVENTS`.

## Control Flow
- `os_setup_epoll()` creates the shared epoll instance, and the add/modify/delete helpers keep host fds registered with per-fd callback data pointers.
- `os_waiting_for_events_epoll()` blocks in `epoll_wait()` and caches the event array for later indexed queries.

## Dependencies
- Direct includes reference: `<stdlib.h>`, `<errno.h>`, `<sys/epoll.h>`, `<signal.h>`, `<string.h>`, `<irq_user.h>`, `<os.h>`, `<um_malloc.h>`.
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- The file is 145 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
