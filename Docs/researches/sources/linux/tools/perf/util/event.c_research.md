# Research: sources/linux/tools/perf/util/event.c

## Purpose

`event.c` provides common perf event utilities: record type naming, stat config decoding, event-specific formatting, machine dispatch wrappers for record processing, kallsyms symbol lookup, address-to-map/symbol resolution, and sample-address correlation helpers.

## Important APIs and Data Structures

- `perf_event__names[]` and `perf_event__name()` map record IDs to names.
- `kallsyms__get_function_start()` and `kallsyms__get_symbol_start()` locate kernel symbol addresses.
- `perf_event__process_*()` wrappers delegate record handling to `machine__process_*()` functions.
- `perf_event__fprintf_*()` functions format COMM, MMAP, MMAP2, namespaces, cgroups, task, AUX, switch, ksymbol, BPF, text poke, schedstat, and generic events.
- `thread__find_map*()`, `thread__find_symbol*()`, `machine__resolve()`, and `thread__resolve()` map sample addresses to threads, maps, DSOs, symbols, filters, sockets, and latency/parallelism metadata.

## Control Flow

Record processing functions are thin dispatchers into machine-level state mutation. Formatting starts with the record name and switches by `event->header.type`. Address resolution finds or creates a thread, chooses host/guest and user/kernel maps from cpumode, optionally loads kernel maps, applies thread/DSO/symbol/parallelism filters, and resolves symbols when maps are available.

## Dependencies

The file depends on perf maps, machines, threads, DSOs, symbols, sessions, namespaces, BPF events, binary printing, stat config, schedstat generated headers, and Linux perf event definitions.

## Integration Points

Perf report, script, record diagnostics, and session processing use this file to interpret raw `union perf_event` records. It connects event streams to `machine` state and to hist filtering/symbol resolution.

## Risks

Correct cpumode handling is critical for host versus guest filtering. `machine__resolve()` obtains thread references that callers must account for as documented. Formatting assumes event payloads match header types and expected variable-length layouts. Symbol filters can match by name or address string and can silently filter samples when maps are missing.

## Test and Build Signals

Useful signals include successful processing of every record type listed in `perf_event__names[]`, correct MMAP2 build-id formatting, guest/host address resolution, kallsyms lookup for functions and aliases, schedstat formatting for versions 15-17, and correct behavior with symbol/DSO/address filters.
