# Research: sources/linux/tools/tracing/rtla/src/timerlat_u.h

## Purpose
`timerlat_u.h` declares the user-space timerlat workload dispatcher interface shared between timerlat command code and `timerlat_u.c`.

## Important APIs/Data Structures
`struct timerlat_u_params` is the central contract. `should_run` is written by timerlat control code to request children keep running. `stopped_running` is written by the dispatcher when all child processes are gone. The config fields are `cpu_set_t *set`, `char *cgroup_name`, and `struct sched_attr *sched_param`. The only function prototype is `timerlat_u_dispatcher()`.

## Control Flow
The header does not implement control flow, but it defines the bidirectional state used by the dispatcher thread and caller: caller initializes fields, starts the dispatcher as a pthread, later clears `should_run`, and observes `stopped_running`.

## Dependencies
It requires `cpu_set_t` and `struct sched_attr` to be visible from includers, typically through RTLA common headers and `utils.h`.

## Integration Points
Timerlat top/hist setup passes CPU, cgroup, and scheduling configuration through this structure when `--user-threads` is active. Main loops use `stopped_running` to stop measurements once all user workload processes exit.

## Risks
The struct exposes raw pointers and integer synchronization flags. Lifetime must outlive the dispatcher thread, and flag access is not atomic. Any future move to asynchronous cancellation or multiple dispatchers should tighten this contract.

## Test/Build Signals
Compilation validates type visibility. Runtime behavior is exercised only through timerlat user-thread modes, requiring tracefs timerlat support and appropriate privileges.
