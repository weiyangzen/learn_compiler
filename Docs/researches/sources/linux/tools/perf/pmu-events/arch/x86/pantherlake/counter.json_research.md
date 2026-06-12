# Research: sources/linux/tools/perf/pmu-events/arch/x86/pantherlake/counter.json

## Purpose

This file declares Panther Lake PMU counter capacity metadata. It lists the number of fixed and generic counters for `cpu_atom`, `cpu_core`, and `iMC`, which lets perf size and constrain event scheduling for each unit.

## Important APIs and Data Structures

The file is a JSON array with three objects. Each object has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. The entries are `cpu_atom` with 7 fixed and 8 generic counters, `cpu_core` with 4 fixed and 10 generic counters, and `iMC` with 0 fixed and 5 generic counters.

## Control Flow

There is no executable control flow. Perf's PMU event tooling reads this data as capacity metadata and associates the counts with the named PMU units. The values influence how many events can be programmed together and how generated event tables describe the available hardware resources.

## Dependencies

The file depends on the same pmu-events JSON convention used by the adjacent Panther Lake event files. Its `Unit` names must match the units referenced elsewhere in this directory, especially `cpu_core`, `cpu_atom`, and memory-controller events using `iMC`.

## Integration Points

This file integrates with event descriptors that include `Counter` lists and `Unit` selectors. Schedulers and generated tables use these counter counts to reason about event placement. The `iMC` entry provides capacity information for integrated memory controller PMU events even though the listed work item's event files are mainly core and atom PMU descriptors.

## Risks

Incorrect counter counts can make perf accept impossible event groups or reject valid ones. Because the values are string-encoded numbers, tooling must parse them consistently with other perf counter metadata. Unit-name drift would silently disconnect these capacities from event descriptors.

## Test and Build Signals

The primary signal is valid JSON parsing. Perf pmu-events generation should succeed and generated Panther Lake PMU metadata should report the expected counter counts. A runtime signal is whether `perf stat` can schedule event groups up to the expected generic-counter capacity for `cpu_core` and `cpu_atom`.
