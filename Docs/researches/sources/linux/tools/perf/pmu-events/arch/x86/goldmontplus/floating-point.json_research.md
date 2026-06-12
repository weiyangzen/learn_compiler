# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmontplus/floating-point.json

## Purpose
This JSON array defines three Goldmont Plus floating-point related PMU events. It focuses on divider activity, floating-point assists, and retired floating-point divide uops.

## Important APIs/Data Structures
Each record carries `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`, with optional `PublicDescription` and `PEBS`. Event families are `CYCLES_DIV_BUSY`, `MACHINE_CLEARS`, and `UOPS_RETIRED`.

## Control Flow
Consumers select one of the named events and program generic counters `0,1,2,3`. `MACHINE_CLEARS.FP_ASSIST` is PEBS-marked, so sampled use may provide more precise attribution than the two non-PEBS events.

## Dependencies
The file depends on Goldmont Plus PMU encodings for event codes `0xC2`, `0xC3`, and `0xCD`. It has no metric expressions and no MSR filter fields.

## Integration Points
This category complements pipeline events: divider busy cycles and retired divide uops can explain throughput issues, while FP assists connect floating-point behavior to machine clears and speculation recovery.

## Risks
The three events measure different levels of behavior: busy cycles, machine-clear assists, and retired uops. Treating them as interchangeable floating-point operation counts would be incorrect. Sample periods vary from `20003` to `2000003`, so default sampling density differs by event.

## Test/Build Signals
The file parsed as a JSON array with 3 records. All records target generic counters `0,1,2,3`; one record carries `PEBS`.
