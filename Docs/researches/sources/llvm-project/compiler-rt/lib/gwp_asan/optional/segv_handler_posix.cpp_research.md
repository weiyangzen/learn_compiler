# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/optional/segv_handler_posix.cpp

## Purpose
This file implements the POSIX SIGSEGV handler that detects GWP-ASan faults, prints diagnostic reports, supports recoverable mode, and chains unrelated faults to previous handlers.

## Important APIs/Data Structures
Important internals include `dumpReport`, `printHeader`, `sigSegvHandler`, global previous-handler state, callback globals, `RecoverableSignal`, and `HasReportedBadPoolAccess`. Public APIs are `installSignalHandlers()` and `uninstallSignalHandlers()`.

## Control Flow
The installed SIGSEGV handler checks whether the fault address belongs to GWP-ASan, calls allocator pre-report locking/recursion setup, prints a report via crash-handler APIs and backtrace callbacks, then either patches recoverable state or dispatches to the previous handler/default action. Reports include current fault trace, optional deallocation trace, and allocation trace.

## Dependencies
It depends on GWP-ASan common/crash-handler/allocator/options headers, optional handler declarations, POSIX `sigaction`, `signal`, `snprintf`, and integer formatting macros.

## Integration Points
The test harness installs this handler with sanitizer_common backtraces and a test printf. The core allocator calls `preCrashReport()` and `postCrashReportRecoverableOnly()` to coordinate metadata and page permissions.

## Risks
Signal handlers are fragile: callbacks must be signal-safe enough, previous handler chaining must avoid recursion, and recoverable mode permanently marks allocations as crashed. Unknown pool accesses are reported only once to avoid repeated noisy reports.

## Test/Build Signals
Backtrace, recoverable, never-allocated, and crash-handler API tests exercise report text, handler recovery, metadata lookup, and chaining assumptions.
