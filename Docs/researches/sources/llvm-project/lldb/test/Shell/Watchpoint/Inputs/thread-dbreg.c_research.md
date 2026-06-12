# Research: sources/llvm-project/lldb/test/Shell/Watchpoint/Inputs/thread-dbreg.c

## Purpose
C watchpoint fixture that triggers a watched global from both the main thread and a pthread-created subthread.

## Important APIs/Data Structures
Defines global `g_watchme`, `thread_func(void*)`, and `main` using `pthread_create` and `pthread_join`.

## Control Flow
`main` creates a thread, writes `g_watchme = 1`, the worker writes `g_watchme = 2`, and `main` joins the thread. Parent tests set hardware watchpoints and verify thread attribution.

## Dependencies
Depends on `<pthread.h>`, pthread linkage, and target hardware/debug-register watchpoint support.

## Integration Points
Feeds LLDB watchpoint tests for multi-threaded watchpoint hits and debug register management.

## Risks
Scheduling order can vary, so parent tests must account for either main or worker hits as appropriate. Pthread availability is platform-specific.

## Test/Build Signals
No local RUN lines; parent tests build with pthread support and check watchpoint stops.
