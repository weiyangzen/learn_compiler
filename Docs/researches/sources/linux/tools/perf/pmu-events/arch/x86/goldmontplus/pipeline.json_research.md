# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmontplus/pipeline.json

## Purpose
This JSON array defines 42 Goldmont Plus pipeline PMU events. It is the main Goldmont Plus source for branch retirement, branch misprediction, unhalted cycles, retired instructions, divider activity, machine clears, load blocking, issue-slot pressure, delivered uops, and retired uops.

## Important APIs/Data Structures
Records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `SampleAfterValue`, and optional `PEBS`. The file includes programmable counter events on `0,1,2,3` and fixed counter events for retired instructions, core cycles, and reference cycles.

## Control Flow
The file is a flat event table. Consumers resolve an event name, choose whether it uses a generic or fixed counter, program the event selector if needed, and apply PEBS behavior where marked. There is no metric expression layer in this file.

## Dependencies
The descriptors depend on Goldmont Plus PMU encodings for branch, clock, instruction, uop, machine-clear, and load-blocking events. They also depend on fixed-counter handling for `CPU_CLK_UNHALTED` and `INST_RETIRED` records.

## Integration Points
This file integrates with cache, memory, frontend, floating-point, and virtual-memory categories by providing the execution pipeline signals needed to interpret bottlenecks. Branch and uop events can serve as denominators or correlates for stalls and miss events.

## Risks
Goldmont Plus adds entries relative to Goldmont, including an additional retired instruction form and one more machine-clear event; tooling should not assume the two architecture directories are identical. Fixed counter and generic counter entries must remain distinct. PEBS appears on 27 records and must be preserved for precise sampling behavior.

## Test/Build Signals
The file parsed as a JSON array with 42 records. It uses sample periods `20003`, `200003`, and `2000003`, and includes both generic counter lists and fixed counter names.
