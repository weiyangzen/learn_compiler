# Research: sources/linux/tools/perf/util/cacheline.c

## Purpose
Determines and caches the system data cache line size for perf address bucketing helpers.

## Important APIs/data structures
- `cacheline_size()` returns a static cached size.
- `cache_line_size()` uses `sysconf(_SC_LEVEL1_DCACHE_LINESIZE)` when available, otherwise reads sysfs CPU coherency line size.

## Control flow
On first call, `cacheline_size()` populates a static `size`; later calls return it. The fallback path logs debug output if sysfs cannot be read.

## Dependencies
Uses unistd `sysconf` or perf sysfs/debug helpers depending on platform macro availability.

## Integration points
Used by `cacheline.h` inline helpers and any perf code grouping addresses by cache line.

## Risks
If detection fails, `size` may remain zero, which would break bitmasking in callers. The sysfs fallback only checks CPU0 index0 coherency size.

## Test/build signals
Tests should verify nonzero return on supported systems and correct compile path with and without `_SC_LEVEL1_DCACHE_LINESIZE`.
