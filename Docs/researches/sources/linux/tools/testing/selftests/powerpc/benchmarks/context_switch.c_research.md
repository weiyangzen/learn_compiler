# Research: sources/linux/tools/testing/selftests/powerpc/benchmarks/context_switch.c

## Purpose
Measures context-switch throughput between two execution contexts using pipe, yield, or futex handoff, optionally touching VDSO, floating-point, vector, or Altivec state.

## Important APIs/Data Structures
Important data includes `struct actions`, global iteration counters, `pipe_actions`, `yield_actions`, `futex_actions`, shared futex words, and CPU-selection/options state. Helpers pin threads/processes, touch register state, and implement futex mutexes.

## Control Flow
`main` parses benchmark options, selects CPUs and mechanism, starts two threads or processes, arms an alarm, samples iteration deltas in `SIGUSR1`, and prints context-switch rates until timeout.

## Dependencies
Depends on pthreads, fork/shared memory, futex syscalls, CPU affinity, pipes, signals, `gettimeofday`, Altivec headers when available, and `utils.h`.

## Integration Points
Built by the benchmarks Makefile and used for comparative scheduler/regstate-cost measurements in the PowerPC selftest collection.

## Risks
Results depend heavily on CPU topology, scheduler noise, privileges for affinity, and compiler target options. Altivec/VSX touching paths are architecture-sensitive.

## Test/Build Signals
Successful runs print rates and exit zero after the timeout. Failures are setup errors for affinity, pipe/futex/shared memory, or unsupported vector compilation.
