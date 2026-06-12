# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/memory.json

## Purpose
Defines 17 Alder Lake-N memory execution events around load-head retirement classes, memory-ordering machine clears, OCR demand code/data reads, memory retire events, and split-load/store retired operations.

## Important APIs/data structures
The top-level structure is a JSON array with 17 entries. 17 entries define raw PMU aliases with `EventName`; representative names include `LD_HEAD.ANY_AT_RET`, `LD_HEAD.L1_BOUND_AT_RET`, `LD_HEAD.L1_MISS_AT_RET`, `LD_HEAD.OTHER_AT_RET`, `LD_HEAD.PGWALK_AT_RET`, `LD_HEAD.ST_ADDR_AT_RET`, `MACHINE_CLEARS.MEMORY_ORDERING`, `OCR.DEMAND_CODE_RD.DRAM`. Observed fields are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `MSRIndex`, `MSRValue`, `PublicDescription`, `SampleAfterValue`, `UMask`.

## Control flow
The JSON objects become perf aliases. Runtime selection programs core PMU counters with the encoded EventCode and UMask; OCR aliases classify request responses while LD_HEAD aliases classify load behavior at retirement.

## Dependencies
Depends on Alder Lake-N LD_HEAD, MACHINE_CLEARS, MEM_INST_RETIRED, MEM_UOPS_RETIRED, OCR, and SPLIT_* PMU encodings. It is referenced conceptually by load/store-bound and Mem_Exec metrics.

## Integration points
Works with cache.json and virtual-memory.json to separate cache misses, TLB misses, split accesses, memory ordering clears, and retired memory uops.

## Risks
Some events count retired operations while others count request responses or machine clears, so combining them without unit awareness can produce misleading ratios.

## Test/build signals
Validate JSON and generated aliases. Runtime smoke tests should cover LD_HEAD.*, MEM_INST_RETIRED.*, OCR.*, and split access aliases on supported Alder Lake-N systems.
