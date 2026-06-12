# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/counter.json

## Purpose

This file defines Haswell PMU counter topology metadata for perf. It is a JSON array of 4 unit descriptors rather than event descriptors.

The purpose is to tell perf's pmu-events machinery how many fixed and generic counters are available for key Haswell PMU units.

## Important APIs/Data Structures

Each object contains:

- `Unit`: PMU unit name.
- `CountersNumFixed`: number of fixed-function counters.
- `CountersNumGeneric`: number of programmable generic counters.

The units listed are `core`, `CBOX`, `ARB`, and `cbox_0`. The `core` entry has 3 fixed counters and 4 generic counters. `CBOX` and `ARB` each have 0 fixed counters and 2 generic counters. `cbox_0` has 1 fixed counter and 0 generic counters.

## Control Flow

There is no executable flow. Perf's build-time or table-generation logic reads this metadata and associates counter capacity with PMU units. Runtime event scheduling can then use the generated metadata to understand whether a group is schedulable on the relevant unit.

## Dependencies

This file depends on perf's counter metadata schema accepting `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. It also depends on Haswell PMU topology matching these capacities.

The file mixes string and numeric JSON values for counter counts: most counts are strings, while `cbox_0` has a numeric `CountersNumFixed`. Consumers must tolerate both representations or normalize them during parsing.

## Integration Points

The data integrates with Haswell perf PMU event generation and scheduling metadata. It complements event-list files by describing unit capacity rather than individual `EventCode`/`UMask` aliases.

The `core` entry is the main integration point for the Haswell core event files. `CBOX`, `ARB`, and `cbox_0` provide uncore unit capacity metadata for events in other Haswell PMU tables.

## Risks

The mixed numeric/string representation is the main schema risk. Strict consumers expecting only strings or only numbers could fail or misparse `cbox_0`.

Capacity metadata errors would not necessarily break JSON parsing, but they could affect perf event scheduling, group validation, or generated documentation by advertising the wrong number of counters.

## Test/Build Signals

The file is valid JSON and contains 4 unit descriptors. Build signals are successful pmu-events parsing and generated metadata compilation. Behavioral signals are harder to isolate from this file alone, but representative Haswell event groups should schedule consistently with 4 generic core counters and the listed uncore capacities.
