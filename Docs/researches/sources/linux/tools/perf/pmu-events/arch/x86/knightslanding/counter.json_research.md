# Research: sources/linux/tools/perf/pmu-events/arch/x86/knightslanding/counter.json

## Purpose

`counter.json` declares the fixed and generic counter capacity for Knights Landing PMU units. Perf uses this metadata to understand how many events can be scheduled for the core PMU and for uncore-style units such as CHA, EDC, iMC, and M2PCIe.

## Important APIs and Data Structures

- The file is a JSON array of seven unit capacity records.
- Each record has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`.
- `core` declares `CountersNumFixed` `3` and `CountersNumGeneric` `2`.
- `CHA`, `EDC_ECLK`, `EDC_UCLK`, `iMC_DCLK`, `iMC_UCLK`, and `M2PCIe` declare no fixed counters and four generic counters.
- Most counts are encoded as strings, but `iMC_UCLK` uses a numeric `4` for `CountersNumGeneric`, which consumers should tolerate as equivalent capacity metadata.

## Control Flow

The file has no executable control flow. During PMU event table generation, perf parses the unit records and associates each unit name with its counter count. At runtime, this capacity influences whether event groups can be scheduled together, whether events must be multiplexed, and how many events from the same unit can be active concurrently.

## Dependencies

The unit names must match the Knights Landing PMU units used by the event catalogs and exposed by the kernel PMU drivers. The `core` capacity is directly relevant to the listed core event files because their events commonly restrict `Counter` to `0,1`, while the uncore capacities are relevant to event files that target CHA, EDC, iMC, or M2PCIe units.

## Integration Points

This file integrates with perf's PMU event generation and with runtime event scheduling. It is the local capacity companion for `cache.json`, `floating-point.json`, `frontend.json`, `memory.json`, and `pipeline.json`, all of which define named core events that must fit within Knights Landing's small generic core counter set.

## Risks

Incorrect counts can cause perf to either over-schedule impossible event groups or underuse available hardware. The mixed string/numeric representation for `CountersNumGeneric` on `iMC_UCLK` is a schema robustness risk for consumers that expect a single JSON type. Unit-name drift would disconnect capacity data from the corresponding PMU event files even though the JSON remains valid.

## Test and Build Signals

`jq empty` validates the file as JSON. Build signals are successful PMU event generation and no schema/type rejection of the numeric `iMC_UCLK` generic counter count. Runtime signals include sensible grouping behavior: core groups should reflect three fixed counters and two generic counters, while the listed CHA, EDC, iMC, and M2PCIe units should behave as four-generic-counter units with no fixed counters.
