# Research: sources/linux/arch/um/os-Linux/sigio.c

## Purpose
- Detects host SIGIO behavior, manages async file-descriptor registration, and installs the write-side workaround thread when needed.

## Important APIs/Data Structures
- Notable file-scope state: `static struct os_helper_thread *write_sigio_td;`, `static int epollfd = -1;`, `static struct epoll_event epoll_events[MAX_EPOLL_EVENTS];`, `static int pty_output_sigio;`, `static int got_sigio;`.
- Relevant macros or build constants: `MAX_EPOLL_EVENTS`.

## Control Flow
- The file first probes whether the host reliably delivers SIGIO for PTYs; if not, it starts a helper thread that watches registered fds through epoll and synthesizes wakeups.
- Runtime registration functions add or remove individual async fds from that fallback path and mark the kernel side when host SIGIO semantics look broken.

## Dependencies
- Direct includes reference: `<unistd.h>`, `<errno.h>`, `<fcntl.h>`, `<poll.h>`, `<pty.h>`, `<sched.h>`, `<signal.h>`, `<string.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- SIGIO reliability is probed empirically, so timing-sensitive hosts may exhibit intermittent failures that force the workaround path or expose races.
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- The file is 304 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
- A good host either passes the PTY SIGIO probe cleanly or consistently falls back to the workaround thread without dropped input wakeups.
