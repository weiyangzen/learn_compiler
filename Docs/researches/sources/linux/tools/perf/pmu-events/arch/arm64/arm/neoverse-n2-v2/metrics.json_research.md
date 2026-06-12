# Research: sources/linux/tools/perf/pmu-events/arch/arm64/arm/neoverse-n2-v2/metrics.json

## Purpose
Defines derived perf metrics that combine raw PMU events into ratios, MPKI values, operation mix percentages, and cycle accounting views. This file is scoped to `neoverse-n2-v2` and contributes the `metrics` table under the Arm64 Arm CPU PMU event hierarchy.

## Important APIs/Data Structures
- JSON shape: top-level array with 46 entries; schema keys seen here are `ArchStdEvent`, `MetricExpr`, `MetricName`, `BriefDescription`, `MetricGroup`, `ScaleUnit`.
- Event inventory: 4 architectural-standard event references in `ArchStdEvent`; 42 derived metrics in `MetricName`/`MetricExpr`.
- Architectural event aliases include `backend_bound`, `bad_speculation`, `frontend_bound`, `retiring`.
- Metric names include `backend_stalled_cycles`, `branch_misprediction_ratio`, `branch_mpki`, `branch_percentage`, `crypto_percentage`, `dtlb_mpki`, `dtlb_walk_ratio`, `frontend_stalled_cycles`, `integer_dp_percentage`, `ipc`, `itlb_mpki`, `itlb_walk_ratio`, and 30 more.
- Metric expressions reference base counters such as `STALL_SLOT_BACKEND`, `CPU_CYCLES`, `BR_MIS_PRED`, `STALL_BACKEND`, `OP_RETIRED`, `OP_SPEC`, `STALL_SLOT`, `BR_MIS_PRED_RETIRED`, `BR_RETIRED`, `INST_RETIRED`, `BR_IMMED_SPEC`, `BR_INDIRECT_SPEC`, and 29 more.
- Metric groups include `Cycle_Accounting`, `Miss_Ratio`, `Branch_Effectiveness`, `MPKI`, `Operation_Mix`, `DTLB_Effectiveness`, `General`, `ITLB_Effectiveness`, `L1D_Cache_Effectiveness`, `L1I_Cache_Effectiveness`, `L2_Cache_Effectiveness`, `LL_Cache_Effectiveness`, and 1 more.
- Descriptive metadata: 0 entries carry `PublicDescription`; 42 entries carry `BriefDescription`.

## Control Flow
At build time perf parses the JSON array, records each `MetricName`, and later resolves every `MetricExpr` token against available events when users request metric groups or metric names. At run time perf schedules the referenced raw events, reads counters, and evaluates the expression with the declared `ScaleUnit`.
The main ordering dependency is semantic rather than positional: each metric row must name counters that exist in this CPU event set or in the shared architectural event namespace.

## Dependencies
- Depends on perf metric parsing, the pmu-events JSON schema, and the raw events named inside `MetricExpr` strings such as `CPU_CYCLES`, `INST_RETIRED`, cache/TLB events, stall events, and operation-class events.

## Integration Points
- Integrated through `tools/perf/pmu-events` as part of the generated perf PMU event tables for Arm64 CPU model `neoverse-n2-v2`.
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
