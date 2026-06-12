# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmontplus/memory.json

## Purpose
This JSON array defines three Goldmont Plus memory-ordering and misalignment PMU events. It tracks memory-ordering machine clears and load/store page splits from misaligned memory references.

## Important APIs/Data Structures
Records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`; two records also carry `PEBS`. Event prefixes are `MACHINE_CLEARS` and `MISALIGN_MEM_REF`.

## Control Flow
Consumers program one of the three event selector pairs on generic counters `0,1,2,3`. The misaligned load and store page-split events are separated, while memory-ordering machine clears use a pipeline recovery event family.

## Dependencies
The file depends on Goldmont Plus PMU event codes `0x13` and `0xC3`. It has no MSR filters, data-address fields, or metric expressions.

## Integration Points
This category connects memory access behavior to pipeline recovery. It can be combined with cache, virtual-memory, and pipeline files to distinguish page-split penalties from TLB misses, load misses, and machine clears.

## Risks
Misalignment events are specific to page splits, not all unaligned accesses. `MACHINE_CLEARS.MEMORY_ORDERING` is a recovery signal and should not be interpreted as a memory access count. PEBS availability is present for the split reference events but not for the machine-clear event.

## Test/Build Signals
The file parsed as a JSON array with 3 records. All records target generic counters `0,1,2,3`; sample periods are `20003` and `200003`.
