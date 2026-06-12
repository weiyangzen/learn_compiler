# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power8/memory.json

## Purpose

This file defines 35 Power8 raw perf events for memory locality, pump prediction, data memory source attribution, data-side page-table-entry source attribution, memory read/write/castout activity, and nest reference clock behavior. It complements the Power8 cache file by focusing on memory and interconnect scope rather than local cache hierarchy alone.

## Important APIs/Data Structures

The file is a JSON array of raw event objects with `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`.

Important families include:

- Pump prediction for all relevant data types: `PM_CHIP_PUMP_CPRED`, `PM_GRP_PUMP_CPRED`, `PM_GRP_PUMP_MPRED`, `PM_SYS_PUMP_CPRED`, `PM_SYS_PUMP_MPRED`, `PM_PUMP_CPRED`, and `PM_PUMP_MPRED`.
- Demand-load pump prediction: `PM_DATA_CHIP_PUMP_CPRED`, `PM_DATA_GRP_PUMP_CPRED`, `PM_DATA_GRP_PUMP_MPRED`, `PM_DATA_SYS_PUMP_CPRED`, `PM_DATA_SYS_PUMP_MPRED`, `PM_DATA_PUMP_CPRED`, and `PM_DATA_PUMP_MPRED`.
- Memory source attribution: `PM_DATA_FROM_LMEM`, `PM_DATA_FROM_RMEM`, `PM_DATA_FROM_DMEM`, `PM_DATA_FROM_RL4`, and `PM_DATA_FROM_MEMORY`.
- Data-side page table source attribution: `PM_DPTEG_FROM_DL4`, `PM_DPTEG_FROM_DMEM`, and `PM_DPTEG_FROM_RMEM`.
- Memory traffic and thresholds: `PM_MEM_READ`, `PM_MEM_PREF`, `PM_MEM_RWITM`, `PM_MEM_CO`, `PM_L3_CO_MEPF`, and `PM_MEM_LOC_THRESH_*`.
- Timing reference: `PM_NEST_REF_CLK`.

## Control Flow

There is no executable control flow. Perf ingests each object as a raw event alias. The event naming organizes memory analysis around scope prediction first, then data source locality, then memory-system transactions and thresholds.

## Dependencies

The file depends on Power8 PMU support for memory and nest event codes. It also depends on hardware-specific concepts such as chip, group, and system pump scopes; retry due to scope expansion; local, remote, and distant memory; and nest reference clock conversion.

## Integration Points

This file integrates memory-fabric behavior into perf's Power8 catalog. It supports analysis of whether memory accesses were served locally or remotely, whether pump scope prediction was correct, how often pump scope had to expand and retry, and how much LPAR memory traffic appeared as reads, prefetches, RWITM operations, or castouts.

`PM_NEST_REF_CLK` is a notable integration point because its description says to multiply by 4 to obtain PowerBus cycles, making it useful as a timing companion for nest-level analysis.

## Risks

Pump event names are similar across all-data and demand-load-only variants. Misusing `PM_PUMP_*` where `PM_DATA_PUMP_*` is intended would change the measurement population. Several descriptions distinguish misprediction from misprediction with retry; dropping the `_RTY` distinction would hide important latency behavior. Unit conversion for `PM_NEST_REF_CLK` is in text rather than a `ScaleUnit` field, so downstream tools must not assume the raw count is already PowerBus cycles.

## Test/Build Signals

Validation should confirm JSON parsing, public description presence, and perf alias generation for all 35 events. Runtime smoke testing can collect `PM_MEM_READ`, `PM_MEM_PREF`, `PM_NEST_REF_CLK`, and selected pump prediction events on a memory workload to confirm event recognition and plausible nonzero behavior.
