# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/memory.json

## Purpose
This file defines 28 Power10 memory and translation PMU events. The events cover transfer-source PMC events, DERAT/DTLB misses by page size, L3 miss pending cycles, L2/L3 demand misses, load/store completion and misses, non-cacheable loads, and related memory hierarchy behavior.

## Important APIs/data structures
Each JSON object uses `EventName`, `EventCode`, and `BriefDescription`. Representative names include `PM_XFER_FROM_SRC_PMC1`, `PM_DERAT_MISS_4K`, `PM_DTLB_MISS_16G`, `PM_DTLB_MISS_2M`, `PM_LD_L3MISS_PEND_CYC`, `PM_L2_LD_MISS`, `PM_L2_ST_MISS`, `PM_ST_MISS_L1`, `PM_LD_MISS_L1`, `PM_LD_NOT_CACHED`, `PM_LD_CMPL`, and `PM_ST_CMPL`.

## Control flow
Perf's Power10 event generation reads this file with the other model-specific JSON tables. At runtime, perf resolves the memory aliases to Power10 event codes and programs counters for load/store, miss, and translation behavior.

## Dependencies
The file depends on Power10 PMU encodings and PowerPC memory hierarchy terminology. Some event names overlap with compatibility aliases, so correct model-specific mapping and duplicate handling are important.

## Integration points
This table is used with `datasource.json` for deeper source attribution, `cache.json` for cache-specific misses, `frontend.json` for translation/fetch context, and `locks.json` when synchronization bottlenecks interact with memory behavior.

## Risks
Page-size-specific miss events and transfer-source events are easy to misread without platform context. If compatibility aliases and Power10-specific aliases diverge in meaning, scripts using generic names could produce confusing results.

## Test/build signals
Signals include valid JSON, generated table compilation, and no unexpected alias conflicts with PowerPC compatibility events. Runtime checks can use memory bandwidth, cache-thrashing, non-cacheable access, and large-page workloads to verify that the relevant counters change.
