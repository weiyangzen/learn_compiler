# Research: sources/linux/tools/perf/util/synthetic-events.h

## Purpose
Declares perf's synthetic event generation API.

## Important APIs/data structures
Defines `enum perf_record_synth` with task, mmap, cgroup, max, and all masks. Defines `perf_event__handler_t`, the callback signature used by synthesis functions to deliver generated `union perf_event` records.

Declares APIs for attrs, build IDs, mmap2 build IDs, CPU maps, event updates, extra attributes/maps/features, id indexes, kernel/modules/mmap/namespaces/cgroups, sample packing, stat events, thread maps, tracing data, time conversion, comm records, final BPF metadata, pipe synthesis, schedstat, and thread synthesis wrappers. Provides a no-op inline `perf_event__synthesize_bpf_events` when libbpf is unavailable.

## Control flow
The header contains only declarations and the libbpf-disabled inline. Implementations allocate/fill records and dispatch through the provided handler.

## Dependencies
Includes booleans, pid types, Linux compiler/types, perf cpumap, and forward declarations for perf tool/session/machine/evlist/evsel/target/stat/sample structures.

## Integration points
Used by perf record, inject, stat, report/session initialization, pipe output, and machine/thread-map setup code that needs to synthesize metadata into event streams.

## Risks
Callers must provide a handler that accepts records with sometimes-null `sample` or `machine` arguments. Feature availability changes with compile-time options such as libbpf.

## Test/build signals
Header build coverage should include libbpf enabled and disabled configurations. ABI tests should validate that declarations match the record layouts expected by `event.h` and perf data readers.
