# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen4/memory-controller.json

## Purpose

This file defines Zen 4 unified memory controller PMU events for perf. It exposes memory clock cycles, ACTIVATE commands, PRECHARGE commands, CAS commands, and data bus slot clocks, with read/write-specific variants where the hardware supports a read/write mask.

## Important APIs/Data Structures

The file is a JSON array of `UMCPMC` event descriptors. Fields include `EventName`, `EventCode`, `PublicDescription`, `PerPkg`, `Unit`, and optional `RdWrMask`. Event families are `umc_mem_clk`, `umc_act_cmd.*`, `umc_pchg_cmd.*`, `umc_cas_cmd.*`, and `umc_data_slot_clks.*`.

## Control Flow

Perf's pmu-events tooling converts the descriptors into aliases for the UMC PMU. At runtime, perf routes selected aliases to `UMCPMC` counters, applies `RdWrMask` for read or write variants, and reports package-level memory-controller counts.

## Dependencies

The descriptors depend on Zen 4 UMC PMU encodings, perf support for the AMD memory-controller PMU, and metric consumers that understand `UMCPMC` scope. Zen 4 recommended metrics use these events for bus utilization, CAS command rate, read/write ratios, and memory bandwidth formulas.

## Integration Points

This file integrates with perf's uncore event support and the Zen 4 recommended memory-controller metric group. It bridges raw DRAM command and bus-clock counters to user-facing bandwidth and command-rate metrics.

## Risks

Read/write variants depend on `RdWrMask`, not `UMask`, so generic tooling must preserve that field. Counts are package or controller scoped and should not be interpreted as thread-local. Bandwidth metrics derived from these counters depend on correct assumptions about data beat size and active memory-controller topology.

## Test/Build Signals

Signals include valid JSON, generated aliases, `perf list` showing `UMCPMC` events, and `perf stat -M` working for UMC bandwidth and CAS metrics on Zen 4 systems with the memory-controller PMU exposed.
