# Research: sources/linux/tools/perf/pmu-events/arch/arm64/nvidia/t410/ll_cache.json

## Purpose
`ll_cache.json` defines 24 NVIDIA T410 perf PMU table entries for last-level cache counters. In this file the entry mix is 15 architectural aliases, 9 raw/core events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `ArchStdEvent`, `EventCode`, `EventName`, `PublicDescription`. Important names from the start of the table are:

- `L3D_CACHE_ALLOCATE` uses architectural standard event alias: This event counts each memory Write operation that writes an entire line into the L3 data without fetching data from outside the L3 Data. These are allocations of cache lines in the L3 Da....
- `L3D_CACHE_REFILL` uses architectural standard event alias: This event counts each access counted by L3D_CACHE that causes a refill of the L3 Data, or any L1 Data, instruction or L2 cache of this PE, from outside of those caches. This includes the....
- `L3D_CACHE` uses architectural standard event alias: This event counts each memory Read operation or memory Write operation that causes a cache access to the Level 3. This event is a sum of the following Events: * L3D_CACHE_RD(0x00a0) * L3D....
- `LL_CACHE_RD` uses architectural standard event alias: This is an alias to the event L3D_CACHE_RD (0x00a0)..
- `LL_CACHE_MISS_RD` uses architectural standard event alias: This is an alias to the event L3D_CACHE_REFILL_RD (0x00a2)..
- `L3D_CACHE_RD` uses architectural standard event alias: This event counts each Memory Read operation to L3 D-cache from instruction fetch, Load/Store, and MMU translation table accesses. This does not include hardware prefetcher or PRFM instru....

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. Entries with `ArchStdEvent` forward a standard ARM event name into this model-specific catalog, sometimes adding a local description. At runtime perf exposes the resulting names as selectable events; the kernel PMU driver programs the encoded raw or architectural event selected by the user.

## Dependencies
The table depends on ARM architectural standard event names from the PMU event namespace; implementation-defined numeric event encodings. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for NVIDIA T410. Its event names become `perf list` aliases and `perf stat -e` selectors for the matching CPU or PMU. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Long public descriptions should remain consistent with short descriptions so generated documentation and `perf list` output do not diverge. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
