# Research: sources/linux/tools/perf/tests/workloads/noploop.c

## Purpose
This workload provides a minimal busy-wait loop with a recognizable thread name for perf tests that need a simple sampling target with little application logic.

## Important APIs/data structures
The only state is volatile `sig_atomic_t done`. `sighandler()` sets it, and `noploop()` is registered through `DEFINE_WORKLOAD(noploop)`.

## Control flow
`noploop()` names the thread `perf-noploop`, parses an optional duration, installs handlers for `SIGINT` and `SIGALRM`, arms an alarm, and spins in `while (!done) continue;` until a signal arrives.

## Dependencies
The file depends on pthread thread naming, POSIX signals, `alarm()`, `atoi()`, and perf workload registration.

## Integration points
Perf tests use this as a low-noise workload where samples should mostly represent a tight userspace loop associated with a stable comm name.

## Risks
The loop performs no useful work and can be optimized if signal-visible state is mishandled; `volatile sig_atomic_t` is the key guard. Signal delivery is required for normal termination.

## Test/build signals
Build success confirms workload availability. Runtime success is exit after the requested duration, defaulting to one second.
