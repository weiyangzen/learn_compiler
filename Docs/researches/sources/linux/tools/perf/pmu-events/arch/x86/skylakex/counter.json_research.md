# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/counter.json

## Purpose

This JSON file declares the available fixed and generic counter counts for Skylake-X core and uncore PMU units. It is capacity metadata rather than an event list: perf uses it to understand how many events can be scheduled on each PMU unit before multiplexing or constraint handling becomes necessary.

The file contains 10 records covering `core`, `CHA`, `IIO`, `IRP`, `UPI`, `M2M`, `iMC`, `M3UPI`, `PCU`, and `UBOX`.

## Important APIs/Data Structures

The top-level structure is a JSON array of unit-capacity objects. Each object has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`.

The `core` unit declares 3 fixed counters and 4 generic counters. Most uncore units declare 0 fixed counters and 4 generic counters, while `IRP` declares 2 generic counters, `M3UPI` declares 3 generic counters, `iMC` declares 1 fixed and 4 generic counters, and `UBOX` declares 1 fixed and 2 generic counters.

## Control Flow

There is no procedural control flow. The build-time pmu-events pipeline parses this capacity table and associates counter counts with the Skylake-X PMU units. At runtime, event scheduling can use the unit capacity to decide whether selected events fit, need multiplexing, or conflict with unit-specific counter limits.

The practical control path is indirect: event files define what can be counted, while this file defines how many events each unit can count at once.

## Dependencies

The file depends on perf's pmu-events schema for counter metadata and on PMU unit names matching the names used by Skylake-X event files. For example, cache and floating-point core events depend on the `core` entry, while uncore cache, interconnect, memory-controller, UPI, power, and IO event files depend on their respective uncore unit entries.

Correctness also depends on hardware topology and PMU discovery matching these unit names and capacities.

## Integration Points

This file integrates with perf event scheduling and metric evaluation. A metric group that expands to many core events is bounded by the `core` unit's 4 generic counters plus fixed counters when applicable. Uncore event groups are bounded by the relevant unit capacities, such as `CHA` or `iMC`.

The metadata also provides a quick source-level signal for why some Skylake-X metric groups may need multiplexing even when all event names resolve correctly.

## Risks

If a counter count is wrong, perf can overestimate or underestimate schedulability. Overestimation risks failed event programming or invalid grouping; underestimation risks unnecessary multiplexing. Unit-name mismatches are another risk because capacity metadata only helps if event records and runtime PMU names use the same unit identifiers.

The file does not describe event-specific constraints, fixed-counter identities, or topology instance counts, so consumers must not treat it as a complete scheduling model.

## Test/Build Signals

Source validation is successful JSON parsing and a 10-record array with all records containing `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. Build validation is successful perf pmu-events generation with no unknown unit-capacity fields.

Runtime signals include `perf list` showing Skylake-X core and uncore PMUs and perf reporting sensible scheduling behavior for groups that fit or exceed the declared capacities. A simple smoke test is comparing a small core event group that fits four generic counters with a larger group that should multiplex.
