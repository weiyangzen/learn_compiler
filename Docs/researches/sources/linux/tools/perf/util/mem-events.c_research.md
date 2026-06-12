# Research: sources/linux/tools/perf/util/mem-events.c

## Purpose
`mem-events.c` implements perf memory-event discovery, parsing, record-argument generation, memory-data-source formatting, cache-to-cache statistics decoding, and memory-stat categorization. It is the common utility layer behind `perf mem`, memory reporting columns, script output, and c2c analysis.

## Important APIs/Data Structures
- Global defaults: `perf_mem_events__loads_ldlat`, `perf_mem_events[]`, and `perf_mem_record[]`.
- PMU APIs: `perf_mem_events_find_pmu()`, `perf_pmu__mem_events_num_mem_pmus()`, `perf_pmu__mem_events_parse()`, `perf_pmu__mem_events_init()`, `perf_pmu__mem_events_list()`, and `perf_mem_events__record_args()`.
- Formatting APIs: `perf_mem__tlb_scnprintf()`, `perf_mem__lvl_scnprintf()`, `perf_mem__snp_scnprintf()`, `perf_mem__lck_scnprintf()`, `perf_mem__blk_scnprintf()`, and `perf_script__meminfo_scnprintf()`.
- Analysis APIs: `c2c_decode_stats()`, `c2c_add_stats()`, `mem_stat_index()`, and `mem_stat_name()`.

## Control Flow
PMU scanning walks available PMUs with memory-event descriptors. Initialization checks sysfs event files and marks each event supported. Parsing tokenizes the user's memory event string and marks matching global record flags. Record-argument generation iterates memory PMUs and requested event kinds, formats event selectors, appends `-e` arguments, and warns when selected memory PMUs cover only a subset of online CPUs.

Formatting functions read `union perf_mem_data_src` fields from `struct mem_info` and build human-readable strings for operation, memory level, snoop, TLB, lock, and blocked reasons. `perf_script__meminfo_scnprintf()` combines those segments into one script field.

`c2c_decode_stats()` increments load/store, HITM, peer, DRAM, blocked, no-address, no-map, and unparsable counters based on memory op, level, snoop, snoop extension, lock, and block fields. `mem_stat_index()` maps data-source bitfields into compact histogram buckets, and `mem_stat_name()` formats bucket names.

## Dependencies
- Uses PMU scanning, sysfs mount lookup, CPU maps, evsel, debug, symbol, map-symbol, and mem-info helpers.
- Relies on Linux `perf_event.h` memory data-source bit definitions through `mem-info.h`.
- Uses sysfs event files under `bus/event_source/devices/<pmu>/events`.

## Integration Points
- `machine.c` creates `struct mem_info` from samples; this file formats and classifies that resolved data.
- Perf record argument setup uses PMU event names generated here.
- c2c tooling consumes `struct c2c_stats` decode and accumulation helpers declared in the header.

## Risks
- `perf_mem_record[]` is global, so parsing applies across memory PMUs rather than per-PMU configuration.
- `perf_mem_events__record_args()` preallocates storage based on an estimate; event string growth must stay within the formatted 128-byte-per-event assumption.
- Some data-source fields are architecture-specific or incomplete; decoding remote/HITM/peer semantics contains documented platform assumptions.
- Several formatting functions subtract one from `sz` and then use string concatenation, so callers must pass nonzero buffer sizes.

## Test/Build Signals
- Tests should cover PMUs with load/store/load-store descriptors, aux load events, unsupported sysfs events, and hybrid/subset CPU maps.
- Formatting tests should cover NA, hit/miss, memory level numbers, remote hops, snoopx, lock, TLB, and block combinations.
- c2c decode tests should include load, store, no-address, no-map, HITM, peer, local/remote DRAM, and unparsable data sources.
