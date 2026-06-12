# Research: sources/linux/tools/perf/util/cpumap.c

## Purpose
Builds and formats perf CPU maps, converts recorded CPU map data, reads CPU/node topology identifiers, and creates aggregation maps.

## Important APIs/data structures
Exports CPU map constructors from recorded data, empty CPU/aggr map allocation, print helpers, online CPU cache, max CPU/node queries, CPU-to-node setup, topology id getters, aggregation id builders, and equality/empty checks. Key data structures are `perf_cpu_map`, `cpu_aggr_map`, and `aggr_cpu_id`.

## Control flow
Recorded CPU maps are decoded by type: explicit entries, bit masks, or ranges. Aggregation maps iterate CPUs, call a supplied id getter, deduplicate ids, trim allocation, and optionally sort. Sysfs readers lazily initialize max CPU/node values and populate `cpunode_map` by walking node directories.

## Dependencies
Depends on sysfs API helpers, perf/libperf cpumap internals, event CPU map data, Linux bitmap/ctype/zalloc, dirent, and debug logging.

## Integration points
Used by perf stat aggregation, CPU option handling, perf.data CPU map reconstruction, NUMA mapping, and text display of CPU sets/masks.

## Risks
Global max values and `cpunode_map` are lazy and not thread-safe. CPU ids are constrained to `INT16_MAX` in several conversions. `cpu_map__online` caches a static map and is marked thread unsafe. Sysfs absence leads to defaults or `-1` topology ids.

## Test/build signals
Test all recorded map formats, sparse and high CPU numbers, mask formatting, range formatting, sysfs fallback defaults, aggregation dedup/sort, and node map setup.
