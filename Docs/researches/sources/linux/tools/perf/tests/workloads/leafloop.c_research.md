# Research: sources/linux/tools/perf/tests/workloads/leafloop.c

## Purpose
This workload provides stable `parent` and `leaf` symbols for perf script/report tests that need a simple non-inlined call chain with samples in a leaf loop.

## Important APIs/data structures
The file declares `noinline void leaf(volatile int b)` and `noinline void parent(volatile int b)` before defining them. It uses volatile global `a`, volatile `sig_atomic_t done`, and signal/alarm termination.

## Control flow
`leafloop()` parses an optional duration, installs signal handlers, arms an alarm, and calls `parent(sec)`. `parent()` calls `leaf()`, and `leaf()` repeatedly adds `b` to global `a` until `done` is set by `SIGALRM` or `SIGINT`.

## Dependencies
Dependencies are POSIX signals, `alarm()`, `atoi()`, Linux compiler attributes, and perf workload registration.

## Integration points
Perf script/report tests can check that samples and call chains include the explicitly named `parent` and `leaf` symbols.

## Risks
Optimization must not inline or remove the functions; the `noinline` attributes and volatile operations mitigate that. The workload burns CPU and relies on signal delivery for termination.

## Test/build signals
Build success confirms registration and compiler attribute support. Runtime success is normal exit after the selected duration, defaulting to one second.
