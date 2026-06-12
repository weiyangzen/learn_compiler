# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/multiple_threads/main.cpp

## Purpose
This C++ inferior creates a synchronized worker thread that writes a global value, allowing LLDB to test watchpoints across thread lifecycle points.

## Important APIs/Data Structures
Important symbols are global `volatile uint32_t g_val`, pseudo barriers `g_barrier` and `g_barrier2`, `thread_func`, and `main`. It uses `std::thread` and `pseudo_barrier_wait/init`.

## Control Flow
`main` prints a marker before creating the thread, initializes two barriers, launches `thread_func`, prints and passes the first barrier after launch, prints and passes the second barrier after the thread is running, joins the thread, and exits. The worker waits at both barriers and then writes `g_val` in a loop.

## Dependencies
Depends on `pseudo_barrier.h`, `cstdio`, `thread`, and thread-enabled build settings.

## Integration Points
Built by the local makefile and driven by `TestWatchpointMultipleThreads.py`, which uses the printed marker strings as source-breakpoint anchors and watches `g_val`.

## Risks
- Barrier behavior and scheduler timing are essential to deterministic stops.
- Renaming marker strings or `g_val` breaks Python test expectations.
- Volatile global writes must remain visible to LLDB and the compiler.

## Test and Build Signals
- C++ thread build succeeds.
- LLDB can stop at each marker and observe a write watchpoint hit on `g_val`.
