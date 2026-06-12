# Research: sources/linux/tools/perf/util/mem-events.h

## Purpose
`mem-events.h` declares the memory-event configuration and memory-data-source decoding interface for perf. It provides event descriptors, record-selection globals, string-formatting APIs, c2c statistics, and compact memory-stat bucket definitions.

## Important APIs/Data Structures
- `struct perf_mem_event` describes one PMU memory event, including support state, load-latency formatting, aux event config, tag, selector format, and sysfs event name.
- `PERF_MEM_EVENTS__LOAD`, `STORE`, `LOAD_STORE`, and `MAX` index the memory-event arrays.
- `struct c2c_stats` stores cache-to-cache and memory-access counters for load/store, HITM, peer, DRAM, blocked, no-map, and parse failures.
- `enum mem_stat_type` and related bucket enums classify memory operations, caches, memory types, snoop states, and DTLB states.
- Public functions cover PMU discovery, parsing, listing, record argument generation, mem-info formatting, c2c stats, and bucket name/index lookup.

## Control Flow
The header defines the external arrays that command-line parsing and record setup mutate. Consumers first initialize PMU memory events, parse requested tags into `perf_mem_record[]`, generate record arguments, then later format or classify `struct mem_info` data from samples.

## Dependencies
- Uses Linux types and `stdbool.h`.
- Forward-declares `evsel`, `mem_info`, and `perf_pmu`.
- Depends on `mem-info.h` structures at call sites, but only forward-declares them here to keep includes light.

## Integration Points
- Included by `mem-events.c` for implementation and by perf mem/c2c/report code for formatting and statistics.
- `machine.c` includes it while resolving memory samples into `struct mem_info`.

## Risks
- Global record flags mean consumers must reset or manage state between independent command invocations in the same process.
- Bucket enums and `mem_stat_name()` output lengths are coupled to `MEM_STAT_PRINT_LEN`.
- `struct c2c_stats` fields are numerous and hand-accumulated, so new memory source categories require updates in both declaration and implementation.

## Test/Build Signals
- Compile tests should verify command modules can include this header without full PMU or mem-info definitions.
- ABI-style tests should validate enum indexes match histogram storage expectations.
