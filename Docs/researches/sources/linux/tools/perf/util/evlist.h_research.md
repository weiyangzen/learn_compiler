# Research: sources/linux/tools/perf/util/evlist.h

## Purpose

`evlist.h` defines perf's `struct evlist` wrapper around libperf's `perf_evlist` and declares the public utilities for event-list lifecycle, iteration, fd/mmap management, filtering, workload control, control-fd commands, timers, and formatting.

## Important APIs and Data Structures

- `enum bkw_mmap_state` documents the backward overwrite mmap state machine: not ready, running, data pending, and empty.
- `struct evlist` embeds `struct perf_evlist` and stores enabled state, ID positions, branch-counter count, mmap arrays, selected/tracking state, stats, session pointer, sideband thread state, control-fd state, event-enable timer pointer, metric events, and deferred samples.
- Iteration macros cover forward, reverse, safe, continue, and CPU-aware evsel traversal.
- `struct evlist_cpu_iterator` carries CPU/evsel indexes and optional affinity state for per-CPU operations.
- Control command constants and `enum evlist_ctl_cmd` define supported external commands.

## Control Flow

Callers allocate/init an evlist, add evsels, create maps, open events, mmap buffers, enable/disable or poll events, parse samples, and eventually close/munmap/delete. The CPU iterator abstracts nested CPU/evsel traversal and restores affinity on exit. Control-fd and timer APIs plug into the same poll array as perf event fds.

## Dependencies

The header depends on libperf internal evlist/evsel headers, perf CPU/thread maps, fd arrays, affinity, event stats, rblist, pthread, signal, and many forward-declared perf util types.

## Integration Points

This is the main event-list contract for perf record, stat, top, script, report/session processing, sideband events, auxtrace, BPF filters, metric groups, and workload launching.

## Risks

`struct evlist` combines many ownership domains, so lifecycle users must pair open/close, mmap/munmap, control init/finalize, timer exit, and evsel deletion correctly. CPU iterator users that break early must call `evlist_cpu_iterator__exit()`. Control command names and max length are ABI-like for external controllers.

## Test and Build Signals

Build variants should cover libtraceevent and eventfd feature guards. Runtime tests should validate iteration on empty and populated evlists, affinity cleanup on early loop exit, control command parsing, timer setup, backward mmap transitions, and correct stats/session integration.
