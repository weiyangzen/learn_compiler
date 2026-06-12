# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/counter.json

## Purpose

`counter.json` defines Rocket Lake PMU counter inventory metadata for Linux `perf`. It tells perf how many fixed and generic counters exist for several Rocket Lake PMU units.

This file does not define events. It describes counter capacity for the `core`, `ARB`, and `CLOCK` units.

## Important APIs/Data Structures

The file is a JSON array of three unit descriptor objects:

- `Unit: core` with `CountersNumFixed: 4` and `CountersNumGeneric: 8`.
- `Unit: ARB` with `CountersNumFixed: 0` and `CountersNumGeneric: 2`.
- `Unit: CLOCK` with `CountersNumFixed: 1` and `CountersNumGeneric: 0`.

The active schema fields are `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. These records support scheduling and capability reporting rather than event encoding.

## Control Flow

The file has no executable control flow. During PMU event table generation or loading, perf reads these unit descriptors and associates counter counts with the corresponding Rocket Lake PMU units. At runtime, event scheduling uses this capacity metadata alongside per-event `Counter` constraints from other JSON files.

## Dependencies

This file depends on the perf PMU JSON schema for counter descriptors and Rocket Lake PMU topology. It also depends on perf recognizing the `core`, `ARB`, and `CLOCK` unit names consistently with event files and kernel-exposed PMU names.

## Integration Points

The metadata integrates with generated PMU tables, event scheduling, and user-facing PMU capability reporting. The `core` counter inventory constrains most core events in the Rocket Lake event files. `ARB` and `CLOCK` provide capacity information for non-core or specialized units that may have separate event catalogs.

## Risks

Incorrect counter counts can cause scheduling failures, unexpected multiplexing, or misleading capability display. Overstating counters may allow event groups that cannot actually run together. Understating counters can prevent valid event combinations from being scheduled.

Type consistency is also a small risk because this file mixes string and numeric JSON values for counter counts. Perf's parser must tolerate the existing representation.

## Test/Build Signals

Useful signals include JSON syntax validation, successful PMU event table generation, and runtime checks that `perf stat` can schedule valid Rocket Lake event groups up to the advertised counter capacity. Capability output should reflect four fixed and eight generic core counters, two generic ARB counters, and one fixed CLOCK counter.
