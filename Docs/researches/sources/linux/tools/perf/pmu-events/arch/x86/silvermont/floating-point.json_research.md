# Research: sources/linux/tools/perf/pmu-events/arch/x86/silvermont/floating-point.json

## Purpose

This JSON file defines the Silvermont floating-point assist event alias for perf. It contains one core PMU event, `MACHINE_CLEARS.FP_ASSIST`, which counts pipeline stalls caused by floating-point operations needing assists.

## Important APIs/Data Structures

The file is a JSON array with one event object. The object includes `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, and `UMask`.

The alias uses event code `0xC3`, unit mask `0x4`, counters `0,1`, and sample-after value `200003`. It has no explicit `Unit` field, relying on the Silvermont architecture directory to imply the core PMU.

## Control Flow

There is no executable control flow. Perf parses the single event object and exposes `MACHINE_CLEARS.FP_ASSIST` as a Silvermont core PMU alias. Runtime selection programs event code `0xC3` with mask `0x4` on one of the two generic counters.

## Dependencies

The alias depends on Silvermont implementing the `MACHINE_CLEARS` event encoding for FP assists. It also depends on perf's shared x86 event-table parsing and on Silvermont's two generic core counters, reflected by `Counter: "0,1"`.

## Integration Points

This event integrates with Silvermont pipeline analysis. It can be correlated with general machine-clear events from `pipeline.json`, retired instruction counts, and workload floating-point behavior to identify performance loss caused by FP assists rather than ordinary arithmetic throughput.

## Risks

The file's narrow scope means losing this one alias removes the category entirely. The event counts stalls due to assists, not all floating-point operations, so using it as a generic floating-point activity counter would be misleading.

## Test/Build Signals

The file parses as valid JSON and contains one entry. Build validation should confirm the event remains `MACHINE_CLEARS.FP_ASSIST` with event code `0xC3` and unit mask `0x4`. Runtime smoke testing should verify the alias appears in `perf list` on Silvermont and can be counted on counters `0,1`.
