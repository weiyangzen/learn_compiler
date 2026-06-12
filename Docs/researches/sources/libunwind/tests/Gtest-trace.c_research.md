# Research: sources/libunwind/tests/Gtest-trace.c

## Purpose
Cross-checks several backtrace APIs against each other, including the signal-context entry point `unw_init_local2()` and `unw_backtrace2()`.

## Important APIs/Data Structures
`unw_getcontext()`, `unw_init_local()`, `unw_init_local2()`, `unw_step()`, `unw_backtrace()`, `unw_backtrace2()`, `backtrace()`, `sigaction()`.

## Control Flow
Builds one call chain for normal tracing and another through a signal handler. It records addresses from explicit `unw_step()` walking, system `backtrace()`, `unw_backtrace()`, and `unw_backtrace2()`, then checks that depths and adjusted program counters are mutually consistent within a one-byte tolerance.

## Dependencies
Uses libunwind, `execinfo`, and signal support.

## Integration Points
Built as `Gtest-trace` and linked against both libunwind variants in `tests/Makefile.am`. `Ltest-trace.c` is the local-only wrapper.

## Risks
The comparisons intentionally tolerate small RIP adjustments, but deeper optimizer or platform differences can still change frame counts. Signal-frame support is also backend-sensitive.

## Test/Build Signals
Direct check target in `Makefile.am`; fast trace internals are also benchmarked separately by `Gperf-trace`/`Lperf-trace`.
