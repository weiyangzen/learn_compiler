# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemep/counter.json

## Purpose

This file declares the Nehalem EP core PMU counter inventory for perf. It is metadata rather than an event list, telling perf tooling that the `core` PMU has four fixed counters and four generic programmable counters.

## Important APIs/Data Structures

The file is a one-element JSON array with one object:

- `Unit`: `core`.
- `CountersNumFixed`: `4`.
- `CountersNumGeneric`: `4`.

This metadata complements the Nehalem EP event JSON files whose event records usually omit an explicit `Unit`.

## Control Flow

There is no runtime logic. Perf's pmu-events tooling reads the object during table generation and associates the Nehalem EP core PMU with its fixed and generic counter counts. At runtime, event scheduling and grouping depend on the available counter inventory described here and by the kernel PMU driver.

## Dependencies

The file depends on perf's counter-metadata schema and on the Nehalem EP architecture/model mapping that selects this directory. It also depends on the hardware PMU exposing the declared number of fixed and generic counters.

## Integration Points

This file integrates with all Nehalem EP event category files because their `Counter` constraints are interpreted against the generic counter count. It also affects user-visible scheduling behavior for `perf stat` event groups and `perf record` sampling configurations.

## Risks

Incorrect counter counts would mislead generated metadata and can cause perf to over-schedule or underuse hardware counters. Because the file has no event aliases, tests that only check `perf list` names may miss breakage here. The values should remain numeric strings if the local schema expects that representation.

## Test/Build Signals

Validation signals include JSON parse success and generated metadata showing four fixed and four generic counters for the Nehalem EP core PMU. Runtime signals are indirect: representative event groups should schedule consistently with a four-generic-counter limit, and fixed-counter events should not be treated as programmable generic events.
