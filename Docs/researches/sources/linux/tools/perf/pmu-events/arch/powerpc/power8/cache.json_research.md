# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power8/cache.json

## Purpose

This file defines 29 Power8 raw perf events for data-cache reload sources, cache misses, page-table-entry data-side reload sources, and data-cache reference counters. It helps perf users attribute demand-load data to L2, L3, L4, local/remote/distant memory, on-chip/off-chip cache, and conflict categories.

## Important APIs/Data Structures

The file is a JSON array of raw event objects. Every object includes `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`. `BriefDescription` is a concise summary; `PublicDescription` carries the user-facing explanation.

Important event families include:

- `PM_DATA_FROM_*`: data-cache reload source attribution, including `L2`, `L2MISS`, `L3`, `L3MISS`, `LL4`, `DL4`, `ON_CHIP_CACHE`, `OFF_CHIP_CACHE`, `RL2L3_*`, and `DL2L3_*`.
- `PM_DATA_FROM_L2_*` and `PM_DATA_FROM_L3_*`: conflict and no-conflict subcategories.
- Translation/cache support: `PM_DATA_TABLEWALK_CYC`, `PM_DPTEG_FROM_L3MISS`, and `PM_DSLB_MISS`.
- Base cache counters: `PM_L1_DCACHE_RELOADED_ALL`, `PM_L1_DCACHE_RELOAD_VALID`, `PM_LD_MISS_L1`, `PM_LD_REF_L1`, and `PM_ST_MISS_L1`.

## Control Flow

The JSON is declarative. Perf registers each event alias and uses the event code when the user selects that event. There is no branching inside the file; the naming scheme encodes a hierarchy from broad data reload source to more specific source and conflict conditions.

## Dependencies

The file depends on Power8 PMU event encoding and the perf PMU-event schema fields used by raw event records. It also depends on the architecture's locality terminology: local core cache, local chip L4, remote and distant chip cache or memory, and modified/shared cache states.

## Integration Points

This file integrates Power8 data-cache source attribution into perf. It is useful for memory hierarchy analysis, cache miss investigation, and demand-load locality diagnosis. The base load/store miss events can also serve as denominators or companion counters for derived metrics outside this file.

## Risks

Many names differ only by locality or cache state, such as `DL2L3_MOD`, `DL2L3_SHR`, `RL2L3_MOD`, and `RL2L3_SHR`; copy/paste or typo errors can invert the meaning. Event descriptions distinguish L2 miss from reload source and distinguish dispatch conflict types, which are easy to flatten incorrectly. The file uses lowercase hexadecimal event codes, so formatting changes should preserve event values exactly.

## Test/Build Signals

Validation should confirm that all 29 entries parse and include both brief and public descriptions. Perf alias generation should expose every `PM_DATA_FROM_*`, base L1 data-cache, and data-side translation event. Runtime testing can use memory-load workloads to check that `PM_LD_REF_L1`, `PM_LD_MISS_L1`, and selected reload-source events are recognized.
