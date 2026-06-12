# Research: sources/linux/tools/perf/bench/epoll-ctl.c

## Purpose
This file benchmarks concurrent `epoll_ctl(2)` operations against a shared epoll instance using eventfd descriptors. It measures add, modify, and delete throughput under sequential or randomized operation patterns.

## Important APIs/Data Structures
- `bench_epoll_ctl()` is the benchmark entry point, compiled under `HAVE_EVENTFD_SUPPORT`.
- `struct worker` stores thread id, pthread handle, per-operation counts, and an eventfd map.
- Operation enum values `OP_EPOLL_ADD`, `OP_EPOLL_MOD`, and `OP_EPOLL_DEL` index worker and aggregate stats.
- `nest_epollfd()` optionally builds an epoll nesting chain up to `EPOLL_MAXNESTS`.
- `do_epoll_op()` and `do_random_epoll_op()` perform measured syscalls.

## Control Flow
The entry point parses options, creates one main epoll fd, optionally nests epoll instances, defaults the thread count to online CPUs, raises `RLIMIT_NOFILE`, initializes stats and thread barriers, and launches workers. Each worker creates its eventfds, optionally pre-adds half the fds when randomized mode is enabled, waits for a common start signal, then either cycles through add/mod/delete for each fd or chooses random operations until the runtime expires. The main thread sleeps, toggles `done`, joins workers, aggregates per-thread operation counts, prints averages and relative deviation, and frees fd maps.

## Dependencies
The benchmark depends on pthreads, eventfd, epoll, resource limits, perf CPU maps, perf mutex/cond wrappers, perf stats helpers, parse-options, and `bench.h` timing globals.

## Integration Points
`bench_epoll_ctl()` is declared in `bench.h` and invoked by the perf bench epoll command path. It uses shared `bench__start`, `bench__end`, and `bench__runtime` timing globals.

## Risks
The code raises file descriptor limits based on `nfds * nthreads`; failure aborts the benchmark. Nested epoll setup allocates `epollfdp` but does not close every nested fd in the visible cleanup path. Randomized mode intentionally allows some syscalls to fail and only counts successful operations, so interpretation differs from sequential mode. CPU affinity can be disabled, changing comparability.

## Test/Build Signals
Build signal is `HAVE_EVENTFD_SUPPORT` with epoll/eventfd headers. Runtime signals include output for ADD/MOD/DEL averages, behavior with `--randomize`, `--nested`, `--noaffinity`, and correct aborts on `epoll_create`, `eventfd`, `pthread_create`, or `setrlimit` failure.
