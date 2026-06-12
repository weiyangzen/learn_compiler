# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/optional/segv_handler.h

## Purpose
This header declares the optional signal-handler interface that prints GWP-ASan crash reports for sampled heap errors.

## Important APIs/Data Structures
It declares `installSignalHandlers(GuardedPoolAllocator *, Printf_t, PrintBacktrace_t, SegvBacktrace_t, bool Recoverable)` and test-only `uninstallSignalHandlers()`.

## Control Flow
Clients initialize a `GuardedPoolAllocator`, then install signal handlers with print and backtrace callbacks. The `Recoverable` flag controls whether GWP-ASan returns after reporting or delegates/terminates.

## Dependencies
It depends on the allocator header, optional backtrace types, and optional printf type.

## Integration Points
`tests/harness.h` installs this handler for death and recoverable crash-report tests. POSIX and Fuchsia source files provide platform-specific implementations.

## Risks
The POSIX implementation asserts that all callbacks are non-null. Handler installation order matters because it chains to the previous SIGSEGV handler for unrelated faults.

## Test/Build Signals
Crash-report, backtrace, recoverable, and never-allocated tests validate handler behavior.
