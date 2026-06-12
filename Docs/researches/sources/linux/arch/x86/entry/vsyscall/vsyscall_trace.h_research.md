# Research: sources/linux/arch/x86/entry/vsyscall/vsyscall_trace.h

## Purpose
Defines the tracepoint used to observe which legacy vsyscall service is being emulated.

## Important APIs/Data Structures
The file declares a single `TRACE_EVENT(emulate_vsyscall, TP_PROTO(int nr), ...)` that records the decoded service number. It also sets `TRACE_SYSTEM vsyscall` and the include path/file metadata required by the tracepoint generator.

## Control Flow
There is no runtime logic here beyond tracepoint metadata generation. Callers in `vsyscall_64.c` invoke `trace_emulate_vsyscall(vsyscall_nr)` when emulation begins.

## Dependencies
Depends on Linux tracepoint infrastructure and on the include-path conventions for generated trace headers.

## Integration Points
This header gives observability to the vsyscall emulation path without adding local printk noise. It integrates directly with the `CREATE_TRACE_POINTS` inclusion in `vsyscall_64.c`.

## Risks
Trace headers are mechanically sensitive to include-path and multiple-read conventions. Breaking those macros can cause build issues that are sometimes non-obvious.

## Test/Build Signals
Build signals are successful tracepoint code generation and linkage. Runtime signals are the presence of `vsyscall:emulate_vsyscall` trace events with the expected `nr` values when legacy vsyscall emulation is exercised.
