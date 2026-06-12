# Research: sources/linux/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l1i_cache.json

## Purpose
`l1i_cache.json` defines 12 Fujitsu Monaka perf PMU table entries for L1 instruction cache counters. In this file the entry mix is 10 architectural aliases, 2 raw/core events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `ArchStdEvent`, `BriefDescription`, `EventCode`, `EventName`. Important names from the start of the table are:

- `L1I_CACHE_REFILL` uses architectural standard event alias: This event counts operations that cause a refill of the L1I cache. See L1I_CACHE_REFILL of ARMv9 Reference Manual for more information..
- `L1I_CACHE` uses architectural standard event alias: This event counts operations that cause a cache access to the L1I cache. See L1I_CACHE of ARMv9 Reference Manual for more information..
- `L1I_CACHE_DM_RD` uses event code `0x0207`: This event counts L1I_CACHE caused by demand read access..
- `L1I_CACHE_REFILL_DM_RD` uses event code `0x020F`: This event counts L1I_CACHE_REFILL caused by demand read access..
- `L1I_CACHE_LMISS` uses architectural standard event alias: This event counts operations that cause a refill of the L1I cache that incurs additional latency..
- `L1I_CACHE_HWPRF` uses architectural standard event alias: This event counts L1I_CACHE caused by hardware prefetch..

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
