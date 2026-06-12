# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmontplus/frontend.json

## Purpose
This JSON array defines eight Goldmont Plus front-end PMU events. It covers branch address clears, predecode restrictions, instruction-cache accesses, instruction-cache hits and misses, and microcode sequencer entries.

## Important APIs/Data Structures
Records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. Event families are `BACLEARS`, `DECODE_RESTRICTION`, `ICACHE`, and `MS_DECODED`.

## Control Flow
The descriptors are direct event-selector mappings. Consumers program event code and mask on generic counters `0,1,2,3` and use the descriptions to interpret whether the count represents a front-end redirect, cache event, or microcode sequencer condition.

## Dependencies
The file depends on Goldmont Plus front-end PMU encodings `0x80`, `0xE6`, `0xE7`, and `0xE9`. It does not declare PEBS, MSR filters, or metric formulas.

## Integration Points
These events integrate with pipeline and virtual-memory analysis by explaining front-end delivery issues. `ICACHE.MISSES` and ITLB/page-walk events can be correlated, while `BACLEARS` connects branch prediction corrections to pipeline disruption.

## Risks
The `BACLEARS` variants split all, conditional, and return cases; using the all-event together with subevents can double count if interpreted as independent buckets. `ICACHE.ACCESSES`, `ICACHE.HIT`, and `ICACHE.MISSES` should be checked for architectural semantics before computing hit rates from simple subtraction.

## Test/Build Signals
The file parsed as a JSON array with 8 records. All records use generic counters `0,1,2,3` and sample period `200003`.
