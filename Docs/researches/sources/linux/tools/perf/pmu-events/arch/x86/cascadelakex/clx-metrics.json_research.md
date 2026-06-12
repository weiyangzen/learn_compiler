# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/clx-metrics.json

## Purpose

`clx-metrics.json` is the Cascade Lake Xeon derived-metrics table for Linux perf. It does not define executable logic or raw PMU event encodings directly; instead it defines named formulas that perf can evaluate from core, uncore, MSR, cstate, and synthetic input events.

The file gives users high-level measurements such as CPI, operating frequency, cache/TLB miss rates, memory and IO bandwidth, NUMA locality, C-state residency, TSX behavior, and Intel Top-Down Microarchitecture Analysis metrics. These names are surfaced by perf metric workflows such as `perf stat -M <metric>`.

## Important APIs/Data Structures

The top-level structure is a flat JSON array with 284 metric objects. The primary contract fields are:

- `MetricName`: user-visible metric identifier, for example `cpi`, `cpu_operating_frequency`, `memory_bandwidth_read`, `tma_frontend_bound`, `tma_backend_bound`, `tma_fp_arith`, `tma_dram_bound`, `upi_data_receive_bw`, and `tsx_transactional_cycles`.
- `MetricExpr`: expression consumed by perf's metric parser. Expressions combine event aliases, constants, runtime variables, helper functions, and arithmetic. Examples include ratios against `INST_RETIRED.ANY`, bandwidth calculations divided by `duration_time`, and Top-Down formulas using slot counts.
- `MetricGroup`: semicolon-delimited grouping used by `perf list` and metric selection. Groups include broad domains such as `Power`, `SoC`, `Mem`, `MemoryBW`, `Frontend`, `TopdownL1` through deeper Topdown groups, `Flops`, `Pipeline`, `Branches`, `transaction`, and `smi`.
- `ScaleUnit`: optional unit and display scale such as `100%`, `1per_instr`, `1GHz`, `1MB/s`, or `1ns`.
- `BriefDescription` and `PublicDescription`: short and expanded user-facing descriptions.
- `MetricThreshold`, `MetricConstraint`, and `MetricgroupNoGroup`: optional metadata used by perf metric display, thresholding, or grouping behavior.

The formulas reference many raw event aliases from neighboring Cascade Lake Xeon event files, including `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`, `INST_RETIRED.ANY`, `MEM_LOAD_RETIRED.*`, `DTLB_*`, `ITLB_*`, `L2_*`, `FP_ARITH_INST_RETIRED.*`, `IDQ_*`, and uncore aliases such as `UNC_CHA_*`, `UNC_M_CAS_COUNT.*`, `UNC_IIO_*`, and `UNC_UPI_*`. Some expressions also use raw encoded PMU terms such as `cha@UNC_CHA_TOR_INSERTS.IA_MISS\,config1\=...@`.

## Control Flow

There is no in-file control flow. The effective data flow is:

1. Perf's pmu-events tooling parses the JSON array with the rest of the `cascadelakex` PMU metadata.
2. Each object becomes a named metric entry in generated perf tables for the Cascade Lake Xeon model.
3. At runtime, perf resolves `MetricExpr` dependencies into measurable events, schedules compatible counter groups, gathers counts, and evaluates the expression.
4. `MetricGroup`, `ScaleUnit`, descriptions, thresholds, and constraints influence display, grouping, and interpretation rather than hardware programming by themselves.

Metric expressions form implicit dependency chains. For example, top-level Top-Down metrics are derived from lower-level slot, uop, branch, memory, frontend, and backend signals; bandwidth metrics derive byte counts from uncore events and normalize by elapsed time; residency metrics divide cstate residency counters by `msr@tsc@`.

## Dependencies

- Perf's JSON metric schema and metric expression evaluator.
- Cascade Lake Xeon raw event definitions in the same PMU event directory and related x86 PMU metadata.
- Runtime perf variables and helpers used in expressions, including `duration_time`, `#SYSTEM_TSC_FREQ`, `#num_packages`, `#num_dies`, `source_count(...)`, and SMT/package topology-derived values.
- Kernel and hardware support for core PMUs, uncore CHA/iMC/IIO/UPI/PCU-style PMUs, model-specific registers, cstate PMUs, and perf's event scheduling.

## Integration Points

This file is the high-level metric layer for the Cascade Lake Xeon perf model. Raw event JSON files provide selectable event aliases; `counter.json` describes counter capacities; this file composes those pieces into user-facing metrics. The metric names are stable integration points for scripts, dashboards, and command lines that use `perf stat -M`.

The Top-Down metric family is especially integrated: names prefixed with `tma_` and `tma_info_` provide layered breakdowns of retiring, bad speculation, frontend bound, backend bound, memory hierarchy, execution ports, instruction mix, and system summary behavior. Non-TMA metrics integrate with memory, IO, NUMA, power, TSX, SMI, and uncore analysis workflows.

## Risks

- Formula correctness is fragile because event names, encoded raw event terms, topology variables, and units must all line up with perf's parser and Cascade Lake Xeon hardware semantics.
- Many expressions divide by retired instructions, elapsed time, insert counts, or clock counts. Zero or multiplexed counts can produce undefined, noisy, or misleading results if perf does not guard the case.
- Uncore formulas depend on package, die, CHA, memory-controller, IO, and UPI topology. Incorrect source counts or aggregation can skew bandwidth and latency metrics.
- Metric groups are semicolon-delimited strings, so spelling drift can hide metrics from expected group selections.
- Some metrics compose other metric-like helper names. Renaming or removing a lower-level metric/event alias can break higher-level formulas without a syntax error in this file alone.

## Test/Build Signals

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/clx-metrics.json` reports 284 metric entries.
- Structural validation should preserve the observed key set: `BriefDescription`, `MetricConstraint`, `MetricExpr`, `MetricGroup`, `MetricName`, `MetricThreshold`, `MetricgroupNoGroup`, `PublicDescription`, and `ScaleUnit`.
- Perf pmu-events generation should parse all formulas and reject unknown syntax or invalid JSON.
- Runtime smoke tests on Cascade Lake Xeon-class hardware should show representative metrics such as `cpi`, `cpu_operating_frequency`, `memory_bandwidth_read`, `tma_frontend_bound`, `tma_backend_bound`, and `upi_data_receive_bw` in `perf list` and resolve them through `perf stat -M`.
- For formula changes, compare metric output against raw `perf stat -e` inputs to confirm units such as percent, per-instruction ratios, nanoseconds, GHz, and MB/s remain coherent.
