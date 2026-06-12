# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/cache.json

## Purpose
This file defines 4 Power10 cache-related PMU events. The entries focus on load prefetch cache-line misses, L1 instruction cache misses, L1 instruction cache reloads from prefetch, and concurrent run instruction completion.

## Important APIs/data structures
The JSON objects use `EventName`, `EventCode`, and `BriefDescription`. The event names are `PM_LD_PREFETCH_CACHE_LINE_MISS`, `PM_L1_ICACHE_MISS`, `PM_L1_ICACHE_RELOADED_PREF`, and `PM_RUN_INST_CMPL_CONC`.

## Control flow
Perf's Power10 pmu-events generator imports this file with the rest of the Power10 directory. Runtime alias lookup maps these cache event names to Power10 event encodings and programs the PMU for cache and instruction-completion analysis.

## Dependencies
The file depends on the Power10 PMU event-code definitions and the PowerPC mapfile selecting the Power10 directory for matching CPUs. It also depends on perf's PowerPC event parser understanding these event-code strings.

## Integration points
The cache events complement the much larger `datasource.json` memory hierarchy table and Power10 frontend/memory files. `PM_L1_ICACHE_MISS` also overlaps conceptually with generic PowerPC compatibility aliases.

## Risks
The small file is easy to overlook when updating Power10 cache coverage. Users may expect all cache events in this file, but many data-source and memory-cache events are split into other Power10 JSON files.

## Test/build signals
Signals include valid JSON, successful Power10 generated table compilation, and `perf list` showing the four cache aliases. Runtime checks can use instruction-cache-sensitive and prefetch-sensitive workloads to verify counter movement.
