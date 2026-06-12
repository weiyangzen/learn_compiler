# Research: sources/libunwind/tests/mapper.c

## Purpose
Creates a process with a very large number of VMAs so ptrace-based unwinding can measure `/proc/PID/maps` caching behavior under worst-case map scans.

## Important APIs/Data Structures
- local entry points: Copyright
- macros/constants: MAP_ANONYMOUS, MAP_NORESERVE

## Control Flow
Runtime starts in `Copyright` only if that symbol is `main`; otherwise the file exports helper entry points. The logic is straightforward and mostly linear around the listed functions: Copyright.

## Dependencies
- headers: <signal.h>, <stdio.h>, <stdlib.h>, <unistd.h>, <sys/mman.h>
- system/library features touched directly: ptrace, mmap, kill, signal, alarm

## Integration Points
- Integration is narrow: this file mainly serves its local translation unit or build step.

## Risks
- Signal-based control flow is timing-sensitive and can produce flaky failures when handlers, alternate stacks, or masking semantics differ across libc or kernel versions.
- Tracing logic depends on kernel ptrace semantics and child stop states; regressions often manifest as hangs or misleading unwind failures rather than clean assertions.
- Memory-mapping and coredump paths are environment-dependent; filesystem policy, coredump configuration, or address-space layout changes can skip or distort the intended scenario.

## Test/Build Signals
- Successful completion is primarily signaled by zero exit status.
