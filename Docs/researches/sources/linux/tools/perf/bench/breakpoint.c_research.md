# Research: sources/linux/tools/perf/bench/breakpoint.c

## Purpose
This file implements perf bench breakpoint microbenchmarks. One benchmark measures thread create/join overhead while inheritable hardware breakpoints exist; the other measures repeated enable/disable cost while passive and active threads are present.

## Important APIs/Data Structures
- `bench_breakpoint_thread()` runs the thread-creation benchmark.
- `bench_breakpoint_enable()` runs the enable/disable benchmark.
- `breakpoint_setup()` opens a `PERF_TYPE_BREAKPOINT` event with RW byte watchpoint attributes and inheritance.
- `struct breakpoint` stores the watchpoint file descriptor and watched byte.
- `thread_params` and `enable_params` store parsed options.

## Control Flow
`breakpoint_setup()` calls `perf_event_open` for the current process and returns either a file descriptor or negative errno. The thread benchmark creates the requested number of inherited breakpoints, starts parallel controller threads, and each controller repeatedly creates batches of passive futex-waiting threads, wakes them through `futex_wake`, and joins them. The enable benchmark creates one breakpoint, starts passive futex waiters and active spin threads, then times `PERF_EVENT_IOC_DISABLE`/`PERF_EVENT_IOC_ENABLE` loops. Both benchmarks format elapsed time according to `bench_format` and skip cleanly when hardware breakpoint support returns `-ENODEV`.

## Dependencies
The file depends on perf event and hardware breakpoint UAPI headers, `SYS_perf_event_open`, `ioctl`, pthreads, time helpers, `bench.h`, and futex helpers from `futex.h`.

## Integration Points
The entry points are declared in `bench.h` and are selected by the perf bench breakpoint command group. They reuse the global `bench_repeat` and format constants.

## Risks
`repeat` in the thread benchmark is shared across parallel threads through atomic fetch/sub, so the total work distribution is intentionally contended. Passive threads wait on a stack `done` variable that remains valid until all joins complete. The active spin loop can consume CPU aggressively. Results depend on hardware breakpoint availability and perf_event permissions.

## Test/Build Signals
Build requires hardware breakpoint and perf event UAPI headers plus pthread support. Runtime signals include successful skip on unsupported hardware, default/simple output modes, and valid timing for both `perf bench breakpoint thread` and `perf bench breakpoint enable`.
