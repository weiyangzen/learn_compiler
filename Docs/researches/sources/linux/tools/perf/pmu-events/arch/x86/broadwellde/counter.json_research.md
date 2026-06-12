# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/counter.json

## Purpose

`counter.json` declares the number of fixed and programmable counters available for Broadwell-DE PMU units. Perf uses this capacity metadata when planning event groups and deciding whether requested events can be scheduled concurrently for core and uncore measurements.

## Important APIs and Data Structures

- The file is a JSON array of PMU-unit capacity records.
- Each record has `Unit`, `CountersNumFixed`, and `CountersNumGeneric`.
- The `core` unit declares 3 fixed counters and 4 generic counters.
- Uncore units declare generic-only capacity: `CBOX` 4, `HA` 4, `IRP` 2, `PCU` 4, `R2PCIe` 4, `UBOX` 2, and `iMC` 4.
- Counter counts are encoded as strings, matching the schema style used by perf PMU event metadata.

## Control Flow

There is no executable control flow. Perf's PMU event tooling parses this file alongside the event catalogs and associates each PMU unit with its counter capacity. At runtime, scheduler decisions use this information indirectly when events and metrics request multiple counters from the same unit.

## Dependencies

The unit names must match the PMU unit names used by Broadwell-DE core and uncore event files. The declared counts depend on Intel Broadwell-DE hardware topology and must stay consistent with kernel PMU drivers that expose the corresponding core and uncore PMUs.

## Integration Points

This file connects raw event definitions, uncore event catalogs, and derived metrics that combine core and uncore measurements. It matters most when metrics such as memory bandwidth, uncore frequency, package power, and TMA breakdowns request many events at once and perf needs to decide whether grouping is feasible.

## Risks

Incorrect counter counts can cause perf to overpromise concurrent measurement or unnecessarily split events that hardware could count together. Unit-name drift would disconnect capacity metadata from the affected PMU. Because metric formulas can already be counter-heavy, optimistic capacity data may hide multiplexing errors and pessimistic data may reduce metric fidelity.

## Test and Build Signals

Validation signals include successful JSON parsing, generated perf tables that include the Broadwell-DE PMU unit capacities, and realistic grouping behavior when measuring core and uncore events together. Runtime checks should compare event scheduling behavior against Broadwell-DE hardware expectations: 3 fixed and 4 programmable core counters, 4 counters for CBOX/HA/PCU/R2PCIe/iMC, and 2 counters for IRP/UBOX.
