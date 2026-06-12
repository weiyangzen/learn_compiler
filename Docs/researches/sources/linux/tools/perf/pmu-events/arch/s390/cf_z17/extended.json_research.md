# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_z17/extended.json

## Purpose
This file defines the z17 extended CPU-M-CF event set. It expands the basic s390 counter coverage into translation lookaside buffer behavior, transactional execution, cache-line sourcing, simultaneous multithreading diagnostics, branch prediction, decimal/vector execution, NNPA-related activity, and other z17-specific hardware activity.

## Important APIs/Data Structures
The file is an array of 77 event records. Each record uses `Unit`, `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`. `Unit` is consistently `CPU-M-CF`. The names are clustered around several data families: `DTLB2`, `ITLB2`, `TLB2`, `TX_*`, `DCW_*`, `ICW_*`, `IDCW_*`, `CYCLES_*`, `INST_*`, `NNPA_*`, `DFLT_*`, and `MT_DIAG_*`. Event codes are sparse decimal strings from the extended counter space, not a compact continuous table.

## Control Flow
The file is consumed by perf's PMU event generation path as static data. Once converted into generated event tables, perf resolves a requested alias to an event code for the CPU-M-CF PMU. Several entries also participate indirectly in metric evaluation, because the z17 transaction metrics refer to aliases such as `TX_C_TEND`, `DCW_REQ`, `ICW_REQ`, `L1C_TLB2_MISSES`, `DTLB2_MISSES`, and `ITLB2_MISSES`.

## Dependencies
This file depends on z17 hardware support for CPU-M-CF extended counters and on perf's schema accepting decimal event-code strings. It also depends on the basic z17 events for some derived metrics, since extended cache/TLB counters are often used with `CPU_CYCLES`, `INSTRUCTIONS`, and L1 penalty counters defined elsewhere.

## Integration Points
It is a core input to the z17 perf event map. It integrates with the z17 transaction metric file, which calculates CPI, problem-state ratio, cache sourcing percentages, TLB estimates, and transaction counts from this file plus basic counters. Users see these entries as named perf events in `perf list` and can use them in `perf stat` expressions.

## Risks
The most important risk is breaking metric references by renaming or deleting an event. Sparse event codes make accidental duplication harder to notice without tooling. Many similarly named cache-source events differ only by data versus instruction cache, on-chip versus off-drawer, or intervention state, so copy errors would be hard for users to detect from perf output alone.

## Test/Build Signals
JSON validity and pmu-events generation are the basic build signals. Stronger checks include verifying unique `EventName` and `EventCode` values within `CPU-M-CF`, and evaluating the z17 metric expressions against the generated event table to ensure all referenced aliases resolve.
