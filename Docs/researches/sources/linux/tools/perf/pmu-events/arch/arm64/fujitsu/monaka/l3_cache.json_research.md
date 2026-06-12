# Research: sources/linux/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l3_cache.json

## Purpose
`l3_cache.json` defines 31 Fujitsu Monaka perf PMU table entries for L3 cache counters. In this file the entry mix is 3 architectural aliases, 28 raw/core events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `ArchStdEvent`, `BriefDescription`, `EventCode`, `EventName`. Important names from the start of the table are:

- `L3D_CACHE` uses architectural standard event alias: This event counts operations that cause a cache access to the L3 cache, as defined by the sum of L2D_CACHE_REFILL_L3D_CACHE and L2D_CACHE_WB_VICTIM_CLEAN events..
- `L3D_CACHE_RD` uses architectural standard event alias: This event counts access counted by L3D_CACHE that is a Memory-read operation, as defined by the L2D_CACHE_REFILL_L3D_CACHE events..
- `L2D_CACHE_REFILL_L3D_CACHE` uses event code `0x0390`: This event counts operations that cause a cache access to the L3 cache..
- `L2D_CACHE_REFILL_L3D_CACHE_DM` uses event code `0x0391`: This event counts L2D_CACHE_REFILL_L3D_CACHE caused by demand access..
- `L2D_CACHE_REFILL_L3D_CACHE_DM_RD` uses event code `0x0392`: This event counts L2D_CACHE_REFILL_L3D_CACHE caused by demand read access..
- `L2D_CACHE_REFILL_L3D_CACHE_DM_WR` uses event code `0x0393`: This event counts L2D_CACHE_REFILL_L3D_CACHE caused by demand write access..

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. Entries with `ArchStdEvent` forward a standard ARM event name into this model-specific catalog, sometimes adding a local description. At runtime perf exposes the resulting names as selectable events; the kernel PMU driver programs the encoded raw or architectural event selected by the user.

## Dependencies
The table depends on ARM architectural standard event names from the PMU event namespace; implementation-defined numeric event encodings. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for Fujitsu Monaka. Its event names become `perf list` aliases and `perf stat -e` selectors for the matching CPU or PMU. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
