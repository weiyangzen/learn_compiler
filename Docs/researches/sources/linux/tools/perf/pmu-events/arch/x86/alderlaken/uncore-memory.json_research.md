# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/uncore-memory.json

## Purpose
Defines 25 Alder Lake-N uncore memory-controller events, including free-running MC0/MC1 read/write CAS counts, activation counts, CAS counts, DRAM thermal states, prefetch reads, precharge causes, and VC0/VC1 read/write requests.

## Important APIs/data structures
The top-level structure is a JSON array with 25 entries. 25 entries define raw PMU aliases with `EventName`; representative names include `UNC_MC0_RDCAS_COUNT_FREERUN`, `UNC_MC0_WRCAS_COUNT_FREERUN`, `UNC_MC1_RDCAS_COUNT_FREERUN`, `UNC_MC1_WRCAS_COUNT_FREERUN`, `UNC_M_ACT_COUNT_RD`, `UNC_M_ACT_COUNT_TOTAL`, `UNC_M_ACT_COUNT_WR`, `UNC_M_CAS_COUNT_RD`. The file uses explicit PMU `Unit` values: `iMC`, `imc_free_running_0`, `imc_free_running_1`. Observed fields are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, `Unit`.

## Control flow
Perf imports these aliases for iMC and imc_free_running units. Runtime selection programs memory-controller PMUs rather than core counters, with free-running entries using their dedicated unit names.

## Dependencies
Depends on the iMC, imc_free_running_0, and imc_free_running_1 PMU units. The file mixes regular UNC_M_* controller events with UNC_MC*_RDCAS/WRCAS freerun counters.

## Integration points
Provides memory-controller visibility for bandwidth, command mix, precharge behavior, and thermal-state analysis. It complements core memory/cache events by observing memory traffic at the uncore controller.

## Risks
Per-channel and free-running unit distinctions matter; aggregation across MC0 and MC1 must be explicit. Event scope is not per-core, so comparing directly with core events requires package and workload placement awareness.

## Test/build signals
JSON validation must preserve Unit values. Runtime signals include perf list entries under iMC/free-running PMUs and read/write CAS counters changing under memory bandwidth workloads.
