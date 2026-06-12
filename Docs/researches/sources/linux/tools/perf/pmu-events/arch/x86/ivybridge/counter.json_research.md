# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/counter.json

## Purpose
This JSON file declares Ivy Bridge PMU counter topology rather than individual events. It tells perf's event tooling how many fixed and generic counters exist for the `core`, `ARB`, and `CBOX` units.

## Important APIs/data structures
The file is a JSON array with three objects. Each object has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. The declared units are `core` with 3 fixed and 4 generic counters, `ARB` with 1 fixed and 2 generic counters, and `CBOX` with 0 fixed and 2 generic counters.

## Control flow
There is no runtime logic in this file. Perf's PMU event tooling reads these declarations as capacity metadata. That metadata informs event scheduling, generated documentation, and the relationship between event definitions and the counters available on each PMU unit.

## Dependencies
The declarations depend on Ivy Bridge PMU hardware topology and on perf's schema support for counter-description files. The `Unit` strings must match the unit names used by Ivy Bridge event files and by the kernel PMU drivers that expose those counters.

## Integration points
This file integrates with other Ivy Bridge `pmu-events` JSON files by describing the counter resources those events consume. Core events in cache, frontend, floating-point, memory, virtual-memory, and other categories rely on the `core` unit capacity, while uncore event files can rely on unit-specific entries such as `ARB` and `CBOX`.

## Risks
Incorrect counter counts would not change a single event encoding, but they can mislead perf's generated metadata and users trying to reason about group scheduling. Unit-name mismatches would be more serious because they can disconnect event files from the counter topology they are meant to describe.

## Test/build signals
The main build signal is successful parsing as a counter metadata JSON file. Practical validation is that generated Ivy Bridge PMU metadata reports the expected fixed and generic counter counts and that grouped event scheduling behavior on Ivy Bridge matches the declared capacities.
