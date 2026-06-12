# Research: sources/linux/tools/perf/util/evlist.c

## Purpose

`evlist.c` implements perf's event-list lifecycle and runtime control. It manages collections of `evsel` objects, CPU/thread maps, opening/closing perf fds, mmap ring buffers, sample ID lookup, filters, workload forking, enable/disable control, control-fd commands, delayed enable timers, branch-counter metadata, and event-name formatting.

## Important APIs and Data Structures

- Lifecycle and collection APIs: `evlist__init()`, `evlist__new*()`, `evlist__delete()`, `evlist__add()`, `evlist__remove()`, `evlist__splice_list_tail()`, and `evlist__close()`.
- Runtime setup: `evlist__create_maps()`, `evlist__open()`, `evlist__mmap_ex()`, `evlist__mmap()`, `evlist__munmap()`, `evlist__apply_filters()`, and mmap page parsers.
- Event operation: `evlist__enable*()`, `evlist__disable*()`, `evlist__poll()`, `evlist__parse_sample()`, `evlist__event2evsel()`, and ID/hash helpers.
- Workload and control: `evlist__prepare_workload()`, `evlist__start_workload()`, `evlist__cancel_workload()`, `evlist__parse_control()`, `evlist__initialize_ctlfd()`, `evlist__ctlfd_process()`, and event-enable timer helpers.
- Miscellaneous support includes CPU affinity iteration, tracepoint filters, backward mmap state transitions, weak group reset, tracking events, branch counter abbreviation, and evsel name uniquification.

## Control Flow

An evlist is initialized around `perf_evlist`, populated with evsels, assigned CPU/thread maps, opened per evsel, optionally mmapped, and then polled/parsed by session code. CPU iteration may set scheduler affinity to reduce IPIs while opening/enabling per-CPU events. Sample ID positions are recalculated before open and used to map incoming records back to evsels.

Workload preparation forks a child, blocks it on a pipe until events are ready, then releases it via `evlist__start_workload()`. Control-fd processing reads line-oriented commands, toggles all or named events, lists evsels, or surfaces snapshot/stop/ping commands to callers. Delayed enable timers use `timerfd` and sorted non-overlapping time ranges to alternate enabling and disabling non-dummy events.

## Dependencies

This file depends on libperf `perf_evlist`/`perf_evsel`/mmap APIs, perf `evsel`, PMU, target, thread/cpu maps, affinity, auxtrace mmap parameters, BPF filters, parse-events, perf sysctls, timerfd, fork/pipe/wait, ioctl, and Linux bit/hash helpers.

## Integration Points

Nearly every perf command that records, stats, traces, or reports events interacts with evlists. It bridges parsed event selectors to kernel `perf_event_open` fds, mmap buffers, BPF filters, auxtrace buffers, workload execution, and session sample parsing.

## Risks

Resource ordering is delicate: fds, mmap refs, poll entries, timerfds, workload pipes, and evsel IDs must be cleaned up on every error path. Backward mmap state transitions are constrained and invalid transitions silently do nothing. Sample ID compatibility across evsels is required for reliable event-to-evsel mapping. Control commands are capped at 64 bytes and parsed by prefix. Several sparse features depend on build options such as libtraceevent and eventfd.

## Test and Build Signals

Signals include successful `perf record/stat` open and mmap flows, correct cleanup after open/mmap/filter errors, control FIFO/fd enable-disable/list behavior, delayed enable range handling, workload cork/release behavior, sample parsing with multiple evsels and `sample_id_all`, tracepoint/BPF filter application, and mmap-size validation against `perf_event_mlock_kb`.
