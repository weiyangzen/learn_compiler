# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power8/floating-point.json

## Purpose

This file defines two Power8 raw perf events for fixed-point unit occupancy state: both FXUs busy and both FXUs idle. Although the file name says floating-point, the event names and descriptions are about `fxu0` and `fxu1`.

## Important APIs/Data Structures

The file is a JSON array with two event objects. Each object includes `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`.

The events are:

- `PM_FXU_BUSY` with event code `0x2000e`, described as `fxu0 busy and fxu1 busy`.
- `PM_FXU_IDLE` with event code `0x1000e`, described as `fxu0 idle and fxu1 idle`.

## Control Flow

There is no executable control flow. Perf registers the two aliases, and users can collect them directly to understand whether both fixed-point units are simultaneously busy or idle. The two events are complementary state indicators, but the file does not define a derived utilization metric.

## Dependencies

The file depends on Power8 PMU support for the two FXU state event codes and the standard raw-event JSON schema. It also depends on consumers preserving the distinction between the file category and the FXU-specific event names.

## Integration Points

These events integrate with perf's Power8 event catalog as low-level execution-unit state counters. They can be paired with instruction completion, dispatch, or stall events from other categories to reason about fixed-point execution pressure or underutilization.

## Risks

The main risk is naming/category confusion: the path category is `floating-point.json`, but the records are fixed-point unit events. Tooling that infers behavior from the file name rather than `EventName` and descriptions could mislabel the events. With only two entries, coverage is intentionally narrow and should not be treated as a complete floating-point event set.

## Test/Build Signals

Validation should confirm both entries parse, include public descriptions, and generate perf aliases. Runtime smoke testing should verify that `PM_FXU_BUSY` and `PM_FXU_IDLE` are recognized on Power8 and can be collected on integer-heavy and idle workloads.
