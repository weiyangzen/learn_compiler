# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/other.json

## Purpose

This file holds Skylake PMU events that do not fit the more focused cache, memory, front-end, floating-point, or pipeline categories. It currently contains hardware interrupt reception and memory-disambiguation history reset events.

## Important APIs/data structures

The file is a JSON array with 2 event records. Both records use the standard event fields: `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and descriptions where available. `HW_INTERRUPTS.RECEIVED` uses event code `0xCB` and counts hardware interruptions received by the processor. `MEMORY_DISAMBIGUATION.HISTORY_RESET` uses event code `0x09` and has only a brief self-naming description.

## Control flow

There is no executable flow. Perf loads the records as event aliases and programs the raw event code plus umask when the user or a metric selects one of these names.

## Dependencies

The file depends on Skylake PMU support for these miscellaneous event selectors and on perf's event JSON schema. It is intentionally separate from more domain-specific files so that uncommon events can still be exposed without forcing them into an inaccurate category.

## Integration points

The integration point is the Skylake perf event alias table. `HW_INTERRUPTS.RECEIVED` may support OS, interrupt, or system-noise analysis, while `MEMORY_DISAMBIGUATION.HISTORY_RESET` may connect to pipeline or memory ordering investigations even though it is not stored in those category files.

## Risks

The file is small, so missing descriptions or weak categorization are the main risks. `MEMORY_DISAMBIGUATION.HISTORY_RESET` lacks a public description, which limits user-facing clarity. Moving either event into another category without preserving aliases could affect scripts that expect the current event name to remain available.

## Test/build signals

Static checks should parse the JSON and verify both records contain `EventName`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`. Runtime smoke tests can check `perf list` for both aliases and, where possible, observe that interrupt-heavy or memory-disambiguation-sensitive workloads can resolve the events without PMU programming errors.
