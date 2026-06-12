# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen4/recommended.json

## Purpose

This file defines recommended Zen 4 perf metrics and selected aliases. It aggregates raw branch, cache, TLB, decoder, data fabric, and memory-controller events into user-facing metrics for branch prediction, L1/L2/L3 cache behavior, fill sources, TLB misses, macro-op dispatch/retirement, fabric traffic, and UMC command and bandwidth statistics.

## Important APIs/Data Structures

The JSON array mixes event descriptors and metric descriptors. Event entries use fields such as `EventName`, `EventCode`, `UMask`, `PerPkg`, and `Unit`; metric entries use `MetricName`, `MetricExpr`, `MetricGroup`, and `ScaleUnit`. Groups include `branch_prediction`, `l1_dcache`, `l2_cache`, `l3_cache`, `tlb`, `decoder`, `data_fabric`, and `memory_controller`.

## Control Flow

Perf parses the file during pmu-events generation. At runtime, requested metrics cause perf to resolve every referenced event, schedule the relevant core, L3, data fabric, or memory-controller PMUs, collect counts, and evaluate expressions for ratios, bandwidths, and command rates.

## Dependencies

The metrics depend on Zen 4 raw event files for branch, cache, core, memory, other, data-fabric, and memory-controller counters. They also depend on expression helpers such as ratio calculations and on perf support for mixed PMU units including `DFPMC`, `L3PMC`, and `UMCPMC`.

## Integration Points

This file is the main recommended-metric integration layer for Zen 4. It connects hardware-specific raw counters to stable metric names that users can request through `perf stat -M` and inspect through metric groups.

## Risks

Mixed PMU metrics can hit scheduling, privilege, or topology constraints. Formulas can break if any referenced raw event alias is renamed or removed. Some metric names appear more than once for memory-controller ratios/rates, so consumers must handle duplicates exactly as perf's metric loader expects.

## Test/Build Signals

Signals include valid JSON, successful metric table generation, `perf list --metrics` showing all Zen 4 groups, and representative `perf stat -M` runs for L1/L2/L3 cache, TLB, data-fabric, and UMC bandwidth metrics on Zen 4 hardware.
