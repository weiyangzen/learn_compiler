# Research: sources/linux/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/l2_cache.json

## Purpose
`l2_cache.json` defines 36 Fujitsu Monaka perf PMU table entries for L2 cache and L2 TLB counters. In this file the entry mix is 22 architectural aliases, 14 raw/core events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `ArchStdEvent`, `BriefDescription`, `EventCode`, `EventName`. Important names from the start of the table are:

- `L2D_CACHE` uses architectural standard event alias: This event counts operations that cause a cache access to the L2 cache. See L2D_CACHE of ARMv9 Reference Manual for more information..
- `L2D_CACHE_REFILL` uses architectural standard event alias: This event counts operations that cause a refill of the L2 cache. See L2D_CACHE_REFILL of ARMv9 Reference Manual for more information..
- `L2D_CACHE_WB` uses architectural standard event alias: This event counts every write-back of data from the L2 cache caused by L2 replace, non-temporal-store and DC ZVA..
- `L2I_TLB_REFILL` uses architectural standard event alias: This event counts operations that cause a TLB refill of the L2I TLB. See L2I_TLB_REFILL of ARMv9 Reference Manual for more information..
- `L2I_TLB` uses architectural standard event alias: This event counts operations that cause a TLB access to the L2I TLB. See L2I_TLB of ARMv9 Reference Manual for more information..
- `L2D_CACHE_RD` uses architectural standard event alias: This event counts L2D_CACHE caused by read access..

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
