# Research: sources/linux/tools/perf/pmu-events/arch/test/test_soc/cpu/uncore.json

## Purpose
This file defines synthetic uncore CPU-side events for perf's test SoC. It exercises uncore units, comma-separated unit names, Intel-style CBO fields, free-running PMU naming, and event names containing hyphens.

## Important APIs/Data Structures
The file contains seven event objects. Fields include `EventCode`, `EventName`, `BriefDescription`, `PublicDescription`, `Unit`, and, for one CBO event, `UMask`, `Counter`, `CounterMask`, `Invert`, and `EdgeDetect`. Units include `hisi_sccl,ddrc`, `CBO`, `hisi_sccl,l3c`, `imc_free_running`, and `imc`. Event names include `uncore_hisi_ddrc.flux_wcmd`, `UNC_CBO_XSNP_RESPONSE.MISS_EVICTION`, `event-hyphen`, `event-two-hyph`, `uncore_hisi_l3c.rd_hit_cpipe`, `uncore_imc_free_running.cache_miss`, and `uncore_imc.cache_hits`.

## Control Flow
The pmu-events generator reads these static definitions and emits synthetic uncore event metadata. At lookup time, perf should preserve unit-qualified behavior and event names with punctuation. No metric expressions are evaluated in this file.

## Dependencies
The file depends on the event schema accepting uncore `Unit` values and optional low-level encoding fields. It also depends on parser handling for comma-separated units and hyphenated event names.

## Integration Points
This fixture integrates with perf's test SoC uncore event coverage. It overlaps conceptually with system uncore test data but is located under `cpu/uncore.json`, so it tests CPU-map handling of uncore-style events.

## Risks
Hyphenated names can be mishandled by parsers that treat hyphen as an operator in expressions. Comma-separated units must remain strings. Optional CBO fields must not be dropped by generators that only handle basic event records.

## Test/Build Signals
Expected signals include JSON validity, generated entries for all seven aliases, preservation of unit strings, and tests confirming that `event-hyphen` and `event-two-hyph` survive name parsing unchanged.
