# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/datasource.json

## Purpose
This file defines 367 Power10 data-source PMU events. It is the detailed memory hierarchy attribution table for loads, instruction fetches, marked events, local/remote cache and memory sources, on-chip/off-chip sources, conflict classifications, and all-source aggregations.

## Important APIs/data structures
Each event object uses `EventName`, `EventCode`, and `BriefDescription`. Names include base counters such as `PM_LD_HIT_L1`, `PM_LD_REF_L1`, `PM_DATA_FROM_L2MISS`, and `PM_DATA_FROM_MEMORY`; source families such as `PM_INST_FROM_L2`, `PM_DATA_FROM_L3`, `PM_DATA_FROM_LMEM`, `PM_DATA_FROM_RMEM`, `PM_DATA_FROM_ONCHIP_CACHE`, and `PM_DATA_FROM_ANY_MEMORY`; and marked variants prefixed with `PM_MRK_`.

## Control flow
During build, the perf generator converts this large JSON table into Power10 event aliases. At runtime, perf resolves the selected data-source alias to a Power10 PMU encoding and counts where instructions or data were sourced from, including marked-event variants for sampled or marked instruction flows.

## Dependencies
The file depends on Power10 PMU encoding definitions and the PowerPC mapfile selecting the Power10 directory. It also depends on perf's generated-table size handling because this is one of the largest files in the subset.

## Integration points
The table integrates with Power10 `memory.json`, `cache.json`, and `marked.json` by providing detailed source attribution for memory behavior. It is a key input for diagnosing locality, remote memory access, cache conflicts, and marked load/instruction behavior in perf workflows.

## Risks
The size and repetitive naming patterns create high risk of copy/paste mistakes, swapped event codes, or descriptions that do not match the source family. Marked and unmarked variants must stay aligned; otherwise sampled analyses can disagree with aggregate counts.

## Test/build signals
Signals include JSON parse success, generated table compilation without duplicate names, and acceptable generator performance with hundreds of entries. Runtime signals include `perf list` coverage and workload-driven changes in L1/L2/L3/local/remote memory source counters.
