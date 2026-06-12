# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/floating-point.json

## Purpose

This JSON file defines Snow Ridge core PMU events for floating-point divide and floating-point assist behavior. It is a focused three-event catalog for diagnosing expensive FP divide activity and microcode assists.

## Important APIs/Data Structures

The file is a JSON array of event objects with `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. `UOPS_RETIRED.FPDIV` also has `PEBS: "1"`, indicating precise sampling support.

The records are `CYCLES_DIV_BUSY.FPDIV`, which counts cycles when the floating-point divider is busy; `MACHINE_CLEARS.FP_ASSIST`, which counts floating-point operations retired with microcode assists; and `UOPS_RETIRED.FPDIV`, which counts retired floating-point divide uops, including x87 and SSE divides and x87 square root.

All three events use generic core counters `0,1,2,3`.

## Control Flow

The file has no procedural logic. Perf generation translates the JSON records into symbolic core PMU events. Runtime selection programs the event code and umask for the chosen name.

A normal investigation flow compares `UOPS_RETIRED.FPDIV` with `CYCLES_DIV_BUSY.FPDIV` to estimate divider utilization per retired divide uop, then checks `MACHINE_CLEARS.FP_ASSIST` when unexpected FP slowdowns suggest microcode-assisted operations.

## Dependencies

The records depend on Snow Ridge core PMU encodings for divider-busy cycles, machine clears due to FP assists, and retired FP divide uops. The PEBS field on `UOPS_RETIRED.FPDIV` depends on hardware and perf support for precise sampling of this event.

The file also depends on the Snow Ridge core counter inventory, which declares four generic programmable counters.

## Integration Points

These events integrate with `perf stat` for aggregate FP divide and assist counts and with `perf record` for precise attribution when PEBS is available. They complement broader pipeline, retirement, and topdown events by explaining a specific class of arithmetic latency.

Compiler and numerical workload investigations can use these names to detect slow divides, square roots, denormal or exceptional FP behavior, and assist-heavy code paths.

## Risks

`CYCLES_DIV_BUSY.FPDIV` explicitly does not imply that the core is stalled waiting for the divider. It is a utilization signal, not a direct lost-cycle count.

`MACHINE_CLEARS.FP_ASSIST` is not a count of all FP operations, instructions, or uops; it only counts operations that required microcode assist. Treating it as general FP throughput would be incorrect. PEBS availability for `UOPS_RETIRED.FPDIV` should be verified on the target system.

## Test/Build Signals

The file parsed as a JSON array with three records. Observed keys are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PEBS`, `PublicDescription`, `SampleAfterValue`, and `UMask`.

Validation should confirm generated perf metadata exposes `CYCLES_DIV_BUSY.FPDIV`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`, and that a Snow Ridge system can schedule them on generic core counters.
