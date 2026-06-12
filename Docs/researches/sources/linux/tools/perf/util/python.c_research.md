# Research: sources/linux/tools/perf/util/python.c

## Purpose
`python.c` builds the `perf` Python extension module. It wraps perf event records, CPU/thread maps, PMUs, counter values, event selectors, event lists, event parsing, metric parsing, metric metadata, polling, mmap reading, and tracepoint id lookup into Python types and module functions.

## Important APIs/data structures
Important Python-facing types are `perf.mmap_event`, `perf.task_event`, `perf.comm_event`, `perf.throttle_event`, `perf.lost_event`, `perf.read_event`, `perf.sample_event`, `perf.context_switch_event`, `perf.cpu_map`, `perf.thread_map`, `perf.pmu`, `perf.counts_values`, `perf.evsel`, and `perf.evlist`. `struct pyrf_event` embeds `union perf_event` plus parsed `perf_sample`. `struct pyrf_evsel` embeds `struct evsel`; `struct pyrf_evlist` embeds `struct evlist`. Module functions include `tracepoint`, `parse_events`, `parse_metrics`, `metrics`, and `pmus`.

## Control flow
Module initialization creates the module, readies all Python types, sets `page_size`, registers type objects, and exports perf constants. Event objects are built by `pyrf_event__new`, which selects a Python type based on `event->header.type`, copies the record, and later has samples parsed by `evsel__parse_sample` during `evlist.read_on_cpu`.

Map wrappers construct perf CPU and thread maps and expose sequence length/indexing. `evsel` initialization builds a `perf_event_attr` from keyword arguments, supports open/read/cpus/threads, and maintains previous counts so `read` returns deltas. `evlist` supports initialization from maps, adding evsels, opening/configuring/mmaping/polling, exposing poll fds, reading one event on a CPU, enabling/disabling, listing metrics, and computing metric expressions from current counter deltas.

Event and metric parser functions create temporary evlists, call core perf parsers, clone the resulting evlists and evsels into Python-owned wrappers, then preserve group-leader and metric-leader relationships by remapping pointers.

## Dependencies
The extension depends on Python C API, perf `evlist`, `evsel`, `counts`, `parse-events`, `record`, `thread_map`, PMU and metricgroup APIs, expression parsing, tracepoint PMU helpers, mmap reading, and optional libtraceevent support for dynamic tracepoint fields.

## Integration points
It is the scripting and embedding bridge for Python users of perf internals. It reuses the same low-level event selection, parsing, mmap, counter read, and metric expression machinery as the perf CLI, exposing those objects through Python sequences and methods.

## Risks
Several wrappers embed C perf objects directly, so ownership and lifetime are delicate. Event copying is bounded by `sizeof(union perf_event)` and rejects larger records instead of dynamically allocating. `read_on_cpu` consumes mmap events before sample parsing failures are returned. Metric computation mutates counter state by reading and updating previous values. Python reference handling must remain exact to avoid leaks or dangling C pointers.

## Test/build signals
Signals include successful Python extension build against the selected Python version, importing `perf`, constructing maps and evsels, opening software/hardware events, mmap/poll/read loops, tracepoint event access, parsing event strings and metric groups, iterating PMUs, listing metric metadata, and running under leak/error instrumentation.
