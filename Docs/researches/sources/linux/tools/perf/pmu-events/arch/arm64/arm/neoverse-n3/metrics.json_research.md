# Research: sources/linux/tools/perf/pmu-events/arch/arm64/arm/neoverse-n3/metrics.json

## Purpose
Defines derived perf metrics that combine raw PMU events into ratios, MPKI values, operation mix percentages, and cycle accounting views. This file is scoped to `neoverse-n3` and contributes the `metrics` table under the Arm64 Arm CPU PMU event hierarchy.

## Important APIs/Data Structures
- JSON shape: top-level array with 67 entries; schema keys seen here are `ArchStdEvent`, `MetricName`, `MetricExpr`, `BriefDescription`, `MetricGroup`, `ScaleUnit`.
- Event inventory: 4 architectural-standard event references in `ArchStdEvent`; 63 derived metrics in `MetricName`/`MetricExpr`.
- Architectural event aliases include `backend_bound`, `bad_speculation`, `frontend_bound`, `retiring`.
- Metric names include `backend_busy_bound`, `backend_cache_l1d_bound`, `backend_cache_l2d_bound`, `backend_core_bound`, `backend_core_rename_bound`, `backend_mem_bound`, `backend_mem_cache_bound`, `backend_mem_store_bound`, `backend_mem_tlb_bound`, `backend_stalled_cycles`, `barrier_percentage`, `branch_direct_ratio`, and 51 more.
- Metric expressions reference base counters such as `STALL_BACKEND_BUSY`, `STALL_BACKEND`, `STALL_BACKEND_L1D`, `STALL_BACKEND_MEM`, `STALL_BACKEND_CPUBOUND`, `STALL_BACKEND_RENAME`, `STALL_BACKEND_MEMBOUND`, `STALL_BACKEND_ST`, `STALL_BACKEND_TLB`, `CPU_CYCLES`, `STALL_SLOT`, `OP_RETIRED`, and 53 more.
- Metric groups include `Topdown_Backend`, `Cycle_Accounting`, `Operation_Mix`, `Branch_Effectiveness`, `Miss_Ratio`, `MPKI`, `DTLB_Effectiveness`, `FP_Precision_Mix`, `FP_Arithmetic_Intensity`, `Topdown_Frontend`, `General`, `ITLB_Effectiveness`, and 5 more.
- Descriptive metadata: 0 entries carry `PublicDescription`; 63 entries carry `BriefDescription`.

## Control Flow
At build time perf parses the JSON array, records each `MetricName`, and later resolves every `MetricExpr` token against available events when users request metric groups or metric names. At run time perf schedules the referenced raw events, reads counters, and evaluates the expression with the declared `ScaleUnit`.
The main ordering dependency is semantic rather than positional: each metric row must name counters that exist in this CPU event set or in the shared architectural event namespace.

## Dependencies
- Depends on perf metric parsing, the pmu-events JSON schema, and the raw events named inside `MetricExpr` strings such as `CPU_CYCLES`, `INST_RETIRED`, cache/TLB events, stall events, and operation-class events.

## Integration Points
- Integrated through `tools/perf/pmu-events` as part of the generated perf PMU event tables for Arm64 CPU model `neoverse-n3`.
- Consumed by perf list/stat/record front ends after CPU identification maps the running system to this model-specific event directory.
- Metric rows integrate with perf metric groups, so users can request grouped derived measurements instead of raw event names.

## Risks
- Metric expressions are only as valid as the event aliases they reference; renaming or omitting a base event can make perf metric evaluation fail or silently report misleading ratios. Division metrics also need workload activity in the denominator.
- CPU model matching is critical; using this table on a different Cortex/Neoverse generation can expose events that are absent, differently encoded, or differently interpreted.
- Metric rows can fail late if a referenced event is renamed, removed, or not schedulable together with the other events needed for the expression.

## Test/Build Signals
- `python3 -m json.tool <file>` should parse the file without errors; malformed JSON blocks perf PMU table generation.
- Building `tools/perf` should regenerate pmu-events tables without schema warnings for this file.
- `perf list --metrics` on matching hardware should show the metric names and groups from this file, and `perf stat -M <metric>` should resolve all referenced events.
- Cross-checking against Arm PMU documentation for this core is the substantive validation for event meaning, because JSON syntax alone cannot prove the hardware signal is correct.
