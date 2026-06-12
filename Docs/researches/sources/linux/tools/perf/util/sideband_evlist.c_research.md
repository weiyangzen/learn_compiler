# Research: sources/linux/tools/perf/util/sideband_evlist.c

## Purpose

This file manages sideband perf events collected through an `evlist` and delivered asynchronously through a polling thread. Sideband events are auxiliary records used while another perf workflow is running, for example to observe metadata changes and invoke per-event callbacks as records arrive.

## Important APIs/Data Structures

- `evlist__add_sb_event()` creates an `evsel` from a supplied `perf_event_attr`, forces `sample_id_all` when needed, stores a sideband callback/data pair, and adds it to the evlist.
- `evlist__set_cb()` applies one callback/data pair to every existing evsel and configures low-watermark wakeups.
- `evlist__start_sb_thread()` creates CPU/thread maps, configures sample IDs for multi-event lists, opens and mmaps evsels, enables them, and starts the polling thread.
- `evlist__stop_sb_thread()` marks the thread done, joins it, and deletes the evlist.
- `perf_evlist__poll_thread()` is the pthread entry point that polls mmaps, reads sideband events, resolves the owning evsel, and invokes callbacks.

## Control Flow

A caller builds or receives an evlist, adds sideband events with callbacks, and starts the sideband thread with target information. Startup creates maps, sets sample-ID layout when multiple events exist, opens each evsel, mmaps the evlist, enables all counters, clears `thread.done`, and calls `pthread_create()`.

The polling thread first calls `unshare(CLONE_FS)` so later namespace switching for symbol/build-id work is not blocked by shared filesystem state. It then loops until drained. While not draining, it polls the evlist with a 1000 ms timeout. For each mmap, it initializes reading, drains available events with `perf_mmap__read_event()`, finds the evsel with `evlist__event2evsel()`, calls `evsel->side_band.cb(event, data)` when available, consumes the event, and marks that data was seen. When stop is requested, the loop drains remaining data and exits once a draining pass finds no events.

Stopping sets `thread.done`, joins the polling thread, and deletes the evlist.

## Dependencies

The file depends on perf evlist/evsel/mmap APIs, perf API probing for sample identifier support, Linux perf event attributes, pthreads, scheduler namespace flags, and debug/warning utilities. It also relies on `struct evsel` carrying `side_band.cb` and `side_band.data` fields and on `struct evlist` carrying mmap and thread state.

## Integration Points

- Used by perf workflows that need event metadata callbacks while collection is in progress.
- Integrates with namespace-sensitive symbol/build-id reading through the `unshare(CLONE_FS)` setup in the worker thread.
- Uses normal evsel open/enable and evlist mmap mechanics, so it shares kernel perf_event setup behavior with the main collection path.
- Sideband callback users receive raw `union perf_event *` records and their private data pointer.

## Risks

- On startup failure, `evlist__start_sb_thread()` deletes the evlist internally and returns `-1`; callers must not also assume ownership remains valid unless their ownership contract accounts for that.
- The polling thread logs a warning when it cannot resolve an evsel, but the event is still consumed.
- `unshare(CLONE_FS)` failure is ignored, which may leave later `setns()` behavior constrained.
- Callback execution occurs in the polling thread; callbacks must be thread-safe and should not block indefinitely.
- `thread.done` is used as a simple shared flag; correctness depends on the surrounding perf threading assumptions.

## Test/Build Signals

- Build requires pthread support and Linux namespace/perf_event headers.
- Startup tests should cover single-event and multi-event evlists, including the `perf_can_sample_identifier()` path.
- Runtime tests should verify callback invocation, event consumption, clean draining after stop, and behavior when event-to-evsel resolution fails.
- Namespace-sensitive tests can validate whether the polling thread can continue to perform target namespace operations after `unshare(CLONE_FS)`.
