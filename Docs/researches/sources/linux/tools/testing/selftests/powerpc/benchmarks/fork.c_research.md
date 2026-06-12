# Research: sources/linux/tools/testing/selftests/powerpc/benchmarks/fork.c

## Purpose
Benchmarks process and thread creation paths: fork, vfork, pthread creation, and optional exec of a small helper.

## Important APIs/Data Structures
Uses CPU affinity helpers, `start_process_on`, global mode flags (`do_fork`, `do_vfork`, `do_exec`), iteration counters, signal handlers, and benchmark loops `bench_fork`, `bench_vfork`, `bench_thread`, and `run_exec`.

## Control Flow
`main` parses options, selects benchmark mode and CPU, starts a worker context, uses alarm/SIGUSR1 sampling to print iteration rates, and the worker repeatedly creates/reaps children or threads until timeout.

## Dependencies
Depends on pthreads, fork/vfork/exec/wait, CPU affinity, signals, shared memory/futex headers, and optional `exec_target` built by the Makefile.

## Integration Points
Part of the PowerPC benchmark suite, especially useful for comparing process creation cost under different kernel configurations.

## Risks
Measurements are noisy and environment-dependent. Incorrect `exec_target` path or affinity failure can invalidate exec-mode results. Tight fork loops can stress system limits.

## Test/Build Signals
Success prints iterations/rates until timeout and exits zero. Build failures usually relate to pthread or syscall headers; runtime failures report option or process-control errors.
