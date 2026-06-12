# Research: sources/llvm-project/libcxx/src/support/win32/thread_win32.cpp

## Purpose
Implements libc++ low-level threading primitives on Windows.

## Important APIs/Data Structures
Defines `__libcpp_*` functions for mutexes, recursive mutexes, condition variables, execute-once, thread IDs, thread creation/join/detach, yield/sleep, and TLS. Static assertions match opaque libc++ storage to Win32 types.

## Control Flow
Mutex and condition-variable calls wrap SRW locks, critical sections, and Win32 condition variables. Thread creation allocates thunk data and starts `_beginthreadex`; join waits and closes handles. TLS uses Fiber Local Storage APIs.

## Dependencies
Uses `<__thread/support/windows.h>`, `<chrono>`, `<windows.h>`, `<process.h>`, and `<fibersapi.h>`.

## Integration Points
Backs libc++ `<thread>`, `<mutex>`, condition variables, once flags, and TLS destructor support on Windows.

## Risks
Timed-wait conversion, thunk allocation on thread creation failure, handle ownership, FLS destructor calling convention, and opaque storage ABI matching are risk points.

## Test/Build Signals
Signals include Windows threading tests for mutexes, timed waits, once execution, thread lifecycle, sleep/yield, TLS destructors, and static assertion build failures.
