# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-dp/pipeline.json

## Purpose

This file defines 111 Westmere-EP DP pipeline PMU events. It spans arithmetic units, branch prediction and retirement, clock and instruction retirement, instruction decoder stalls, machine clears, resource stalls, SSE uops, and uop issue/execute/retire behavior.

## Important APIs/Data Structures

The JSON array uses standard event fields plus optional modifiers. `PEBS` appears on retired branch, instruction, SSE uop, and uop retired events. `CounterMask`, `Invert`, `EdgeDetect`, and `AnyThread` appear on cycle/stall/counting variants such as `ARITH.DIV`, `CPU_CLK_UNHALTED.TOTAL_CYCLES`, `UOPS_EXECUTED.CORE_STALL_COUNT`, and `UOPS_ISSUED.CYCLES_ALL_THREADS`.

## Control Flow

The file has no executable control flow. A consumer reads each event object, programs the raw PMU selector fields, and applies optional counter modifiers to distinguish event counts from cycle-qualified measurements. Event ordering groups related families, for example `BR_INST_EXEC.*` followed by `BR_MISP_EXEC.*`.

## Dependencies

The entries depend on Westmere-EP DP core PMU support for precise retired events, fixed/generic counter constraints, and modifier fields such as counter mask and invert. Some uop execution events include `AnyThread`, making them sensitive to thread-level counting semantics.

## Integration Points

This is a central perf event table for pipeline analysis on the DP variant. It integrates with named event lookup for IPC, branch-mispredict, frontend stall, backend resource stall, uop-port pressure, and retirement studies.

## Risks

The risk is semantic drift between similar event names: `_STALL_CYCLES`, `_ACTIVE_CYCLES`, `_TOTAL_CYCLES`, and raw count events differ mainly by modifier fields. Dropping `CounterMask`, `Invert`, `EdgeDetect`, `AnyThread`, or `PEBS` would keep JSON valid but change the measured quantity.

## Test/Build Signals

Validation should confirm 111 entries and the presence of optional modifier fields on the expected cycle/stall events. Build-generated tables should preserve precise markers for retired events and expose branch, clock, resource-stall, and uop families with their full dotted names.
