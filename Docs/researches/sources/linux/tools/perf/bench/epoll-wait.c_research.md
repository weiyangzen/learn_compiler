# Research: sources/linux/tools/perf/bench/epoll-wait.c

## Purpose
This file benchmarks `epoll_wait(2)` throughput using eventfd readiness. It supports one shared epoll queue or one queue per worker, optional edge-triggered and oneshot semantics, nonblocking waits, random writer order, and nested epoll hierarchies.

## Important APIs/Data Structures
- `bench_epoll_wait()` is the entry point under `HAVE_EVENTFD_SUPPORT`.
- `struct worker` stores worker id, optional per-worker epoll fd, pthread handle, operation count, and eventfd map.
- `workerfn()` performs one-event-at-a-time `epoll_wait`, reads the eventfd, and rearms or re-adds descriptors for oneshot/edge-triggered modes.
- `writerfn()` continuously writes to all worker eventfds to keep them ready.
- `shuffle()` randomizes worker or fd order when requested.

## Control Flow
The entry point parses options, creates the shared epoll fd unless `--multiq` is used, optionally creates nesting, defaults worker count to online CPUs minus one, raises `RLIMIT_NOFILE`, launches workers, and then starts a writer thread after workers are blocked on their start condition. Workers register their eventfds with the appropriate epoll fd, wait for start, then loop on `epoll_wait`, read readiness, apply edge/oneshot maintenance, and count operations until `done`. The writer loops through every worker and fd, writing an eventfd value, optionally shuffling order. After the runtime, the main thread stops workers and the writer, aggregates ops/sec per worker, and prints average throughput.

## Dependencies
The file uses pthreads, eventfd, epoll, resource limits, perf CPU maps, perf stats, perf mutex/cond wrappers, parse-options, and shared bench timing globals.

## Integration Points
`bench_epoll_wait()` is declared in `bench.h` and selected by perf bench epoll wait. The benchmark's output format follows the bench framework but primarily reports per-thread throughput plus aggregate stats.

## Risks
Nonblocking mode can return zero events; the code still reads `ev.data.fd`, so behavior depends on how `epoll_wait` fills the event structure when timeout returns 0. Edge-triggered mode uses `EPOLL_CTL_ADD` after reads, so descriptor membership assumptions must match kernel semantics. Nested fd arrays are global and not fully cleaned up in the visible path. Workload balance depends on writer scheduling and eventfd saturation.

## Test/Build Signals
Build requires `HAVE_EVENTFD_SUPPORT`, epoll/eventfd, pthreads, and perf utility support. Runtime signals include successful runs for single queue, `--multiq`, `--edge`, `--oneshot`, `--randomize`, `--nested`, and `--nonblocking`, with average operations/sec output and no blocked shutdown.
