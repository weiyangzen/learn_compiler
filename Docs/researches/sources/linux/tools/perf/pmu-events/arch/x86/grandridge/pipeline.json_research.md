# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/pipeline.json

## Purpose
This JSON array defines 76 Grand Ridge pipeline PMU events. It covers divider activity, branch retirement and misprediction, unhalted clocks, retired instructions, load blocking, machine clears, miscellaneous retired events, serialization, top-down slot classifications, issued uops, and retired uops.

## Important APIs/Data Structures
Records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. Some records use `CounterMask`; three are marked `Deprecated`. Counter fields include generic counters `0,1,2,3,4,5,6,7` and fixed counter aliases for retired instructions and clocks.

## Control Flow
Consumers select an event by name, map it to event selector fields, and use either a generic or fixed counter depending on the `Counter` field. Top-down events such as `TOPDOWN_FE_BOUND`, `TOPDOWN_BE_BOUND`, `TOPDOWN_BAD_SPECULATION`, and `TOPDOWN_RETIRING` provide slot classification inputs for metrics.

## Dependencies
The file depends on Grand Ridge PMU encodings across branch, clock, retired instruction, load blocking, machine clear, miscellaneous, serialization, top-down, and uop families. It has no metric formulas, but the Grand Ridge metrics file likely depends on these event names.

## Integration Points
This is the principal Grand Ridge pipeline event source. It supplies raw events for branch analysis, CPI/IPC style summaries, top-down metrics, and retirement/uop mix calculations. It also links to `other.json` through the deprecated `LBR_INSERTS` alias described there.

## Risks
Deprecated entries such as `BR_INST_RETIRED.IND_CALL`, `MACHINE_CLEARS.SLOW`, and `TOPDOWN_FE_BOUND.ITLB` should not be promoted over their replacements. Top-down slot events are not ordinary event counts and require formula-aware interpretation. Fixed counters must be scheduled separately from generic counters.

## Test/Build Signals
The file parsed as a JSON array with 76 records. It contains one `CounterMask` record, three deprecated records, fixed counter aliases, and sample periods `20003`, `200003`, `1000003`, and `2000003`.
