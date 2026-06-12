# Research: sources/linux/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/metrics.json

## Purpose
This source file is a perf PMU event-table fragment for the Arm Neoverse V3 core PMU. It documents derived perf metrics built from event expressions and contributes 67 JSON object(s) to the Arm64 pmu-events database.
The primary entries covered here are `backend_busy_bound`, `backend_cache_l1d_bound`, `backend_cache_l2d_bound`, `backend_core_bound`, `backend_core_rename_bound`, `backend_mem_bound`, `backend_mem_cache_bound`, `backend_mem_store_bound`, `backend_mem_tlb_bound`, `backend_stalled_cycles`, `barrier_percentage`, `branch_direct_ratio`, `branch_indirect_ratio`, `branch_misprediction_ratio`, and 49 more.

## Important APIs/Data Structures
- The file is a top-level JSON array; each object uses the schema keys `ArchStdEvent`, `BriefDescription`, `MetricExpr`, `MetricGroup`, `MetricName`, `ScaleUnit`.
- `ArchStdEvent` is the dominant data structure in this file. It references standard Arm event identifiers such as `backend_bound`, `bad_speculation`, `frontend_bound`, `retiring` and lets the generator import canonical codes/descriptions.
- Metric records use `MetricName`, `MetricExpr`, and `ScaleUnit`; representative metrics include `backend_busy_bound`, `backend_cache_l1d_bound`, `backend_cache_l2d_bound`, `backend_core_bound`, `backend_core_rename_bound`, `backend_mem_bound`, `backend_mem_cache_bound`, `backend_mem_store_bound`, `backend_mem_tlb_bound`, `backend_stalled_cycles`, `barrier_percentage`, `branch_direct_ratio`, `branch_indirect_ratio`, `branch_misprediction_ratio`, and 49 more.
- Metric grouping is declared through `MetricGroup`, including `Branch_Effectiveness`, `Cycle_Accounting`, `FP_Arithmetic_Intensity`, `FP_Precision_Mix`, `General`, `LL_Cache_Effectiveness`, `MPKI;Branch_Effectiveness`, `MPKI;DTLB_Effectiveness`, `MPKI;ITLB_Effectiveness`, `MPKI;ITLB_Effectiveness;DTLB_Effectiveness`, and 16 more.
- Metric presentation uses `ScaleUnit`, including `100percent of TLB accesses`, `100percent of branches`, `100percent of cache accesses`, `1MPKI`, `1operations per cycle`, `1per branch`, `1per cycle`, `1percent of cycles`, `1percent of operations`.

## Control Flow
There is no executable control flow in this JSON file. The effective flow is data driven: perf tooling parses the array, validates object fields, resolves any architectural aliases, and emits event or metric records into the generated PMU lookup tables.
For metric entries, runtime control continues when `perf stat -M` evaluates `MetricExpr` against collected counters, applies the scale unit, and prints the derived value.

## Dependencies
- perf pmu-events JSON ingestion expects the top-level array of event/metric objects.
- `ArchStdEvent` entries depend on the common Arm architectural event catalog for canonical codes and names.
- Metrics depend on all events named in `MetricExpr` being available under the same PMU/compatibility context.

## Integration Points
Perf exposes these entries as derived metrics in `perf stat -M` and resolves each expression against events from neighboring Neoverse V3 JSON files and shared Arm event names.

## Risks
- `ArchStdEvent` aliases depend on the shared perf event dictionary; stale or renamed aliases break lookup even when this JSON parses.
- Metric expressions reference event names textually, so renaming an input event or changing scale units can invalidate derived results.
- Ratios can divide by zero on idle or unsupported workloads unless perf metric handling preserves its usual guarded evaluation behavior.

## Test/Build Signals
- JSON parse success is the first signal; this file loaded as a top-level array during this research pass.
- A perf pmu-events build should regenerate the event database without schema errors, unknown architectural aliases, duplicate names, or unresolved metric inputs.
- Metric smoke testing should include `perf stat -M` for representative metrics and should check that expressions produce sane units on a matching platform.
