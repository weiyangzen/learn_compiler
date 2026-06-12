# Research: sources/linux/tools/perf/pmu-events/amd_metrics.py

## Purpose
`amd_metrics.py` is an executable generator for AMD Zen perf metric JSON. It builds higher-level metric groups from raw AMD events, optionally emits metric-group descriptions, and adapts selected formulas by Zen model.

## Important APIs/Data Structures
The script imports metric expression primitives from `metric`, including `Event`, `Metric`, `MetricGroup`, `Select`, `Literal`, `d_ratio`, `max`, `has_event`, `LoadEvents`, `JsonEncodeMetric`, and `JsonEncodeMetricGroupDescriptions`. Global expression objects include `interval_sec`, `ins`, `cycles`, and `smt_cycles`. Metric-producing functions include `AmdBr`, `AmdCtxSw`, `AmdDtlb`, `AmdItlb`, `AmdLdSt`, `AmdUpc`, `Idle`, `Rapl`, and `UncoreL3`.

## Control Flow
`main` parses `-metricgroups`, a model name such as `amdzen1`, and an events root directory. It validates that the events path is a directory, loads events from `x86/<model>/`, derives `_zen_model` from the model suffix, constructs a root `MetricGroup`, and prints either encoded metrics or encoded metric-group descriptions. Several builders contain conditional control flow: DTLB metrics are skipped for Zen 4 and later, some events are selected only for Zen 2 or earlier models, and `Select`/`has_event` are used to handle optional SMT and RAPL availability.

## Dependencies
The generator depends on the local perf PMU metric Python support modules `common_metrics` and `metric`, the AMD x86 event JSON tree passed at runtime, and standard modules `argparse`, `math`, `os`, and `typing`. Its formulas assume event names such as `ex_ret_brn`, `ls_dispatch.pure_ld`, `bp_l1_tlb_miss_l2_tlb_hit`, `msr/mperf/`, and `power/energy-pkg/` exist for the selected model or have fallback aliases.

## Integration Points
This script integrates with the perf PMU event build pipeline as a source of generated AMD metric JSON. The output is consumed by the same machinery that loads static metric JSON files, so names such as `lpm_br_total_retired`, `lpm_dtlb_l2_hits`, `lpm_ldst_total_ld`, `lpm_upc`, `lpm_idle`, and `lpm_cpu_power_pkg` become visible through perf metric listing and stat/report paths.

## Risks
Model parsing assumes the model string begins with `amdzen` and ends in an integer. Formula correctness depends on raw event availability, aliases, and counter semantics across Zen generations. Optional branches returning `None` must be accepted by the metric encoder. Ratio-heavy metrics can produce undefined or unhelpful results when denominator events are absent or zero, and RAPL scaling depends on the hard-coded energy unit.

## Test/Build Signals
Useful signals are successful execution for supported models with and without `-metricgroups`, JSON output accepted by the PMU event generator, and `perf list --metrics` showing the generated `lpm_*` metrics. Regression checks should include Zen generation differences, missing optional events, SMT selection, and expression validation for all generated metric formulas.
