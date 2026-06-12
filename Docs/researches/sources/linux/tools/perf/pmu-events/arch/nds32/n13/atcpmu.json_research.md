# Research: sources/linux/tools/perf/pmu-events/arch/nds32/n13/atcpmu.json

## Purpose
This file defines 48 Andes NDS32 N13 ATCPMU events for perf. The events cover branches, calls/returns, instruction classes, interrupts/exceptions, cache/TLB activity, stalls, BIU cycles/requests, data writeback, DMA, and external events.

## Important APIs/data structures
Each entry uses `EventName`, `EventCode`, `BriefDescription`, and `PublicDescription`. Representative names include `cond_br`, `taken_cond_br`, `ret_inst`, `jr_inst`, `jal_jral_inst`, `taken_interrupts`, `load_completed`, `uitlb_access`, `udtlb_access`, `data_dependency_stall`, `dcache_miss_stall`, `cond_br_miss`, `ret_mispredict`, `store_completed`, `uitlb_miss`, `udtlb_miss`, `empty_inst_q_stall`, `lsu_biu_req`, and `external_events`.

## Control flow
Perf's event generation reads this N13 JSON file when building the nds32 PMU tables. Runtime perf event lookup maps user-facing ATCPMU names to `EventCode` values and programs the NDS32 PMU on matching N13 systems.

## Dependencies
The file depends on the nds32 architecture map selecting the `n13` directory and on the ATCPMU hardware interpreting event codes as documented. It also depends on perf's generic JSON-to-table generation logic for non-Arm/non-PowerPC architectures.

## Integration points
This table integrates with perf list/stat for NDS32 hardware and provides the architecture-specific event vocabulary used by any N13 metrics or external profiling scripts. It also bridges lower-level instruction, cache, and bus events into the common perf interface.

## Risks
The architecture is less common than Arm64 or PowerPC, so stale event descriptions or untested codes are a risk. Similar names such as access versus miss, cycle versus request, and branch versus mispredict require precise definitions to avoid misleading analysis.

## Test/build signals
Signals include JSON validation, generated nds32 event table compilation, and `perf list` availability on N13 systems. Runtime checks should use branch-heavy, memory-heavy, and DMA/BIU workloads where possible to confirm counter responsiveness.
