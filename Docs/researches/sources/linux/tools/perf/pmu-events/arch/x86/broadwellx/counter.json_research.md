# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/counter.json

## Purpose

This file describes the number of fixed and generic counters available for BroadwellX core and uncore PMU units. It is a compact array of 11 unit records used by perf's PMU event infrastructure to understand event scheduling capacity for units such as the core PMU, CBOX, memory controller, QPI, UBOX, and other uncore blocks.

## Important APIs/data structures

Each object contains:

- `Unit`: PMU unit name, including `core`, `CBOX`, `HA`, `IRP`, `PCU`, `QPI`, `R2PCIe`, `R3QPI`, `SBOX`, `UBOX`, and `iMC`.
- `CountersNumFixed`: number of fixed counters for that unit.
- `CountersNumGeneric`: number of generic programmable counters for that unit.

The core unit declares 3 fixed and 4 generic counters. Most uncore units declare 4 generic counters and no fixed counters; `IRP`, `R3QPI`, `UBOX`, and `iMC` have unit-specific capacities.

## Control flow

There is no procedural flow. perf's event table generation or scheduling logic reads this table as capacity metadata. When events from the same PMU unit are selected, counter counts constrain whether the group can be scheduled simultaneously or must be multiplexed.

## Dependencies

This file depends on BroadwellX PMU topology and naming conventions used by the adjacent event files. The `Unit` names must match unit names used by raw event records and metric expressions, including uncore references in `bdx-metrics.json` such as CBOX, memory controller, QPI, and related PMU syntax.

## Integration points

The file integrates with perf's generated PMU event metadata for BroadwellX. It informs event grouping, counter allocation, and metric feasibility for events that must be counted together. It is particularly relevant to metrics that combine multiple core and uncore events, because the declared counter capacities influence whether perf can schedule the events without multiplexing.

## Risks

Incorrect counter counts can cause perf to overestimate or underestimate what can be measured in one group. Overestimation may lead to scheduling failures or invalid metric assumptions; underestimation may force unnecessary multiplexing and reduce accuracy. Unit-name drift is also risky because adjacent event and metric files rely on consistent unit naming.

## Test/build signals

The file should parse as a JSON array of 11 objects. Static checks should verify that `CountersNumFixed` and `CountersNumGeneric` are numeric strings and that every `Unit` aligns with BroadwellX PMU names used elsewhere in this directory. Build-time generation of perf PMU tables should succeed without unit-resolution warnings. Runtime evidence would be perf successfully listing/scheduling core and uncore events according to these capacities on BroadwellX hardware.
