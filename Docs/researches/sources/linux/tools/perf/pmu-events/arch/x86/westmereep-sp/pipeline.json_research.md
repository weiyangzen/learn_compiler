# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-sp/pipeline.json

## Purpose

This file defines 111 Westmere-EP SP pipeline PMU events. It provides named events for arithmetic, branches and branch misses, clocks, decode/queue stalls, retirement, machine clears, resource stalls, SSE uop retirement, and uop issue/execute/retire behavior.

## Important APIs/Data Structures

The JSON array uses standard PMU event fields plus optional `PEBS`, `CounterMask`, `Invert`, `EdgeDetect`, and `AnyThread`. Families include `ARITH`, `BACLEAR`, `BR_INST_EXEC`, `BR_MISP_EXEC`, `CPU_CLK_UNHALTED`, `ILD_STALL`, `RESOURCE_STALLS`, `UOPS_EXECUTED`, `UOPS_ISSUED`, and `UOPS_RETIRED`.

## Control Flow

There is no code flow in the file. Perf-style consumers parse the array and apply raw event fields plus optional modifiers to distinguish raw counts, cycles, active cycles, stall cycles, and precise retired-event samples.

## Dependencies

The data depends on Westmere-EP SP pipeline PMU semantics. PEBS-capable retired events depend on precise sampling support, and modifier-heavy uop events depend on correct handling of counter mask, inversion, edge detection, and any-thread semantics.

## Integration Points

This table is the main SP source for pipeline named events. It integrates with perf workflows for branch analysis, IPC and clock accounting, frontend/backend stall diagnosis, uop port pressure, and retirement analysis.

## Risks

Many event names differ only in suffixes such as `STALL_CYCLES`, `ACTIVE_CYCLES`, `TOTAL_CYCLES`, or `COUNT`. If optional modifier fields are dropped, those names can remain syntactically valid while measuring the wrong condition. PEBS markers also need to remain attached to precise retired events.

## Test/Build Signals

Validation should confirm 111 entries and expected optional fields on representative events like `ARITH.DIV`, `UOPS_EXECUTED.CORE_STALL_COUNT`, and `UOPS_RETIRED.STALL_CYCLES`. Generated perf tables should expose all branch, resource-stall, and uop families with full dotted names.
