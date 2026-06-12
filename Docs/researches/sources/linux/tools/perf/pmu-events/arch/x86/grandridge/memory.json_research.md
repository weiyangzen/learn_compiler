# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/memory.json

## Purpose
This JSON array defines 11 Grand Ridge memory execution PMU events. It covers load-head retirement blocking causes, memory-ordering machine clears, misaligned page splits, and offcore demand data/RFO L3 miss filters.

## Important APIs/Data Structures
Records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. Two `OCR` records include `MSRIndex` and `MSRValue` for offcore response filtering. Event prefixes are `LD_HEAD`, `MACHINE_CLEARS`, `MISALIGN_MEM_REF`, and `OCR`.

## Control Flow
Direct events program a Grand Ridge generic counter with event code and mask. `OCR.DEMAND_DATA_RD.L3_MISS` and `OCR.DEMAND_RFO.L3_MISS` require programming `0x1a6,0x1a7` with the listed response filter values.

## Dependencies
The file depends on Grand Ridge PMU event codes `0x05`, `0x13`, `0xB7`, and `0xc3`. It is separate from cache-file `OCR` variants but uses the same offcore response mechanism.

## Integration Points
The `LD_HEAD` records provide memory execution breakdown signals that align with Grand Ridge metrics for memory execution bound and load/store bound analysis. The L3 miss `OCR` events provide raw inputs for bandwidth and miss metrics.

## Risks
`LD_HEAD` events describe blocking categories at retirement and should not be treated as plain memory request counts. Offcore L3 miss records rely on exact MSR filter values. Misaligned page split events capture a narrow pathology and do not represent all split or unaligned access cases.

## Test/Build Signals
The file parsed as a JSON array with 11 records. All records target generic counters `0,1,2,3,4,5,6,7`; two records use MSR filters.
