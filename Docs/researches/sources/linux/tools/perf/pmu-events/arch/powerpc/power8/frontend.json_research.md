# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power8/frontend.json

## Purpose

This file defines 78 Power8 raw perf events for front-end and instruction-side behavior. It covers branch completion and misprediction, instruction cache demand cycles and reloads, IERAT/ITLB/ISLB misses, instruction reload source attribution, instruction-side page-table-entry reload sources, pump prediction for instruction fetches, transactional instruction completion, and basic instruction completion/dispatch counters.

## Important APIs/Data Structures

The top-level structure is a JSON array of raw event objects. Every object has `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`.

Important event families include:

- Branch events: `PM_BACK_BR_CMPL`, `PM_BRU_FIN`, `PM_BR_2PATH`, `PM_BR_CMPL`, `PM_BR_MPRED_CMPL`, and `PM_BR_TAKEN_CMPL`.
- Instruction cache and translation: `PM_IC_DEMAND_CYC`, `PM_IERAT_RELOAD*`, `PM_ISLB_MISS`, `PM_ITLB_MISS`, `PM_L1_ICACHE_MISS`, `PM_L1_ICACHE_RELOADED_ALL`, and `PM_L1_ICACHE_RELOADED_PREF`.
- Instruction reload sources: `PM_INST_FROM_*`, covering L2, L3, L4, local/remote/distant memory, on-chip/off-chip cache, conflict categories, and pump prediction.
- Instruction page table sources: `PM_IPTEG_FROM_*`, mirroring many instruction-cache source locations for TLB page table entry loads.
- Base and transactional counters: `PM_INST_CMPL`, `PM_INST_DISP`, `PM_THRD_CONC_RUN_INST`, `PM_TM_TRANS_RUN_INST`, and `PM_TM_TX_PASS_RUN_INST`.

## Control Flow

The file has declarative data flow only. Perf registers every event alias, and users or derived metrics select them by name. The event names encode the front-end analysis path: branch behavior, then instruction fetch/cache behavior, then instruction-side translation source attribution.

## Dependencies

The file depends on Power8 PMU event codes and instruction-side terminology for cache hierarchy, pump scope, and translation structures. The presence of both `BriefDescription` and `PublicDescription` means documentation and perf output depend on both text fields remaining synchronized.

## Integration Points

This file integrates front-end performance observation into perf's Power8 catalog. It supports direct analysis of branch misses, instruction-cache misses, instruction source locality, instruction TLB reload source, and transactional instruction behavior. The base instruction counters also integrate with higher-level rate or CPI calculations elsewhere in the event catalog.

## Risks

The file contains many similarly named instruction-source and IPTEG-source events. Confusing `PM_INST_FROM_*` with `PM_IPTEG_FROM_*` would mix instruction fetch data with page-table-entry source data. Some descriptions mention specific architectural caveats, such as events not implemented as direct indicators on older processors or always-zero behavior; losing these details can mislead users.

## Test/Build Signals

Validation should confirm that all 78 records parse and that perf generates aliases for every branch, instruction-cache, IERAT, IPTEG, and transactional event. Runtime smoke tests should collect `PM_INST_CMPL`, `PM_INST_DISP`, `PM_BR_MPRED_CMPL`, and `PM_L1_ICACHE_MISS` on a Power8 system to confirm basic front-end event recognition.
