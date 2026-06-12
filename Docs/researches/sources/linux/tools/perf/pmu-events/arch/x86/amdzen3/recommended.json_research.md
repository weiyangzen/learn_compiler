# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen3/recommended.json

## Purpose

This file defines recommended Zen 3 perf metrics and selected named events. It provides higher-level formulas for branch prediction, L2 and L3 cache behavior, instruction-cache and op-cache miss ratios, L1 fill sources, TLB misses, macro-op dispatch and retirement, SSE/AVX stalls, and data fabric traffic.

## Important APIs/Data Structures

The JSON array mixes event descriptors and metric descriptors. Event fields include `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Unit`, and `PerPkg`. Metric fields include `MetricName`, `MetricExpr`, `MetricGroup`, `ScaleUnit`, and sometimes `MetricConstraint`. Representative metrics include `branch_misprediction_ratio`, `all_l2_cache_accesses`, `l3_read_miss_latency`, `op_cache_fetch_miss_ratio`, `l1_dtlb_misses`, `macro_ops_dispatched`, and `all_remote_links_outbound`.

## Control Flow

Perf's pmu-events tooling parses the file and emits both event aliases and metric definitions. When a user requests a metric, perf evaluates the `MetricExpr` by collecting the referenced events and applying helper functions such as ratios, scaling, or arithmetic expressions.

## Dependencies

The metrics depend on event names defined across the Zen 3 PMU JSON set, including core, cache, memory, other, and data-fabric files. Data-fabric metrics depend on `DFPMC` package counters, while cache metrics can depend on `L3PMC` events.

## Integration Points

This file is a user-facing integration layer. It converts raw Zen 3 event aliases into recommended perf metric groups such as `l2_cache`, `l3_cache`, `tlb`, `decoder`, `branch_prediction`, and `data_fabric`.

## Risks

Metric expressions are fragile because a renamed or removed event breaks evaluation. Ratios require valid denominators and may be misleading when workloads do not generate enough events. Mixed core, L3, and data-fabric PMU units can create scheduling constraints or aggregation surprises.

## Test/Build Signals

Signals include JSON validation, successful metric-table generation, `perf list --metrics` showing the recommended metrics, and `perf stat -M` accepting representative cache, TLB, decoder, branch, and data-fabric metrics on Zen 3 hardware.
