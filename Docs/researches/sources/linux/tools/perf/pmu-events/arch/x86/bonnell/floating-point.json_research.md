# Research: sources/linux/tools/perf/pmu-events/arch/x86/bonnell/floating-point.json

## Purpose

`floating-point.json` defines 32 Bonnell floating-point, x87, and SIMD events for perf. It covers floating-point assists, SIMD assists, retired SIMD instructions, saturated SIMD instructions, SIMD uop execution by type, and x87 computational operations.

The file supports analysis of floating-point and vector instruction mix on Bonnell-family systems.

## Important APIs and Data Structures

The top-level data structure is a JSON array of event dictionaries with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`. Some entries also include `PEBS`.

The event families are `FP_ASSIST`, `SIMD_ASSIST`, `SIMD_COMP_INST_RETIRED`, `SIMD_INSTR_RETIRED`, `SIMD_INST_RETIRED`, `SIMD_SAT_INSTR_RETIRED`, `SIMD_SAT_UOP_EXEC`, `SIMD_UOPS_EXEC`, `SIMD_UOP_TYPE_EXEC`, and `X87_COMP_OPS_EXE`.

Three entries carry PEBS metadata: `SIMD_UOPS_EXEC.AR`, `X87_COMP_OPS_EXE.ANY.AR`, and `X87_COMP_OPS_EXE.FXCH.AR`.

## Control Flow

There is no executable control flow in the JSON. Perf generation reads each event object and emits Bonnell event aliases. At runtime, perf programs the selected event code and mask on a compatible counter, and PEBS-capable entries can participate in precise-event collection when supported.

## Dependencies

The file depends on the Bonnell core PMU, perf's event alias generation, and PEBS handling for entries marked with `PEBS`.

It also depends on the naming convention that distinguishes architectural retired-style events with `.AR` from other sampled or execution signals with `.S` suffixes.

## Integration Points

The table integrates with `perf list`, `perf stat`, and `perf record` workflows that inspect FP/SIMD behavior. It complements `pipeline.json`, which covers broader instruction retirement and execution stalls, and `frontend.json`, which covers decode and instruction-cache behavior.

Precise-event metadata is an integration point with sampling. Tools may use PEBS-marked events differently from ordinary counting events.

## Risks

The main risk is confusing retired, executed, and assist events. Several names are similar but represent different stages or event styles, so incorrect descriptions or masks could mislead instruction-mix analysis.

PEBS metadata is high impact. Marking an event precise when it is not, or omitting PEBS from a precise event, changes sampling behavior even though counting may still work.

The two-generic-counter limit from Bonnell counter metadata also limits how many of these events can be grouped.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/bonnell/floating-point.json` reports 32 entries.
- Event families include `FP_ASSIST`, `SIMD_*`, and `X87_COMP_OPS_EXE`.
- Three entries carry a `PEBS` field.
- Perf generation should expose the event aliases and preserve PEBS metadata.
- Runtime smoke tests should collect a representative retired SIMD event and, where supported, verify precise sampling behavior for a PEBS-marked event.
