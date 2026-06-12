# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/srf-metrics.json

## Purpose

This file is the Sierra Forest derived-metrics catalog for Linux `perf`. It defines 142 user-facing metrics that combine raw core, uncore, MSR, cstate, and synthetic perf values into readable ratios, bandwidths, utilization percentages, and top-down microarchitecture analysis signals.

The records are JSON objects consumed as PMU event metadata rather than executable code. Each entry names a metric with `MetricName`, describes it with `BriefDescription` and sometimes `PublicDescription`, and provides a `MetricExpr` expression that perf evaluates from lower-level events.

## Important APIs/Data Structures

The primary data structure is a JSON array of metric objects. Common fields are:

- `MetricName`: stable perf metric identifier, such as `cpi`, `cpu_operating_frequency`, `memory_bandwidth_total`, `tma_backend_bound`, and `upi_data_transmit_bw`.
- `MetricExpr`: expression grammar understood by perf metric parsing. It references raw event names, aliases, constants, and helper terms such as `duration_time`, `#num_packages`, `#SYSTEM_TSC_FREQ`, `max(...)`, and `d_ratio(...)`.
- `MetricGroup`: optional grouping label, including `Power`, `cpu_cstate`, `Flops`, `Summary`, `load_store_bound`, `smi`, and Topdown hierarchy groups such as `TopdownL1;tma_L1_group`.
- `MetricThreshold`: optional threshold expression used by perf to flag notable top-down or bottleneck values. The file contains 28 threshold-bearing records.
- `MetricgroupNoGroup`: optional grouping control. The file contains 10 records with this key.
- `ScaleUnit`: presentation unit such as `100%`, `1per_instr`, `1GHz`, `1MB/s`, `1GT/s`, or `1GFLOPS`.

Important metric families include package/core C-state residency metrics, CPI/IPC/frequency/utilization summaries, TLB miss per-instruction metrics, I/O and memory bandwidth metrics, NUMA locality ratios, SMI accounting, top-down level 1 through level 3 metrics, floating-point arithmetic mix metrics, branch mix and branch mispredict metrics, memory/load/store bottleneck ratios, and UPI transmit bandwidth.

## Control Flow

There is no runtime control flow inside this file. Its effective flow is data-driven:

1. Perf's PMU event tooling reads the Sierra Forest architecture directory.
2. Each metric object is registered under its `MetricName` and optional `MetricGroup`.
3. When a user requests a metric or metric group, perf parses `MetricExpr`.
4. The expression resolver maps identifiers such as `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`, `UNC_CHA_TOR_INSERTS.*`, `UNC_M2M_*`, `UNC_IIO_*`, `UNC_UPI_*`, cstate aliases, and MSR aliases to concrete events.
5. Perf schedules the needed raw events, evaluates the expression over measured counts and synthetic values, and formats the result using `ScaleUnit`.

Top-down metrics build on one another. For example, level 1 metrics divide slots among retiring, bad speculation, frontend bound, and backend bound; level 2 and level 3 records refine those categories into branch resteer, machine clears, ifetch bandwidth/latency, core bound, memory scheduler, and resource-bound components.

## Dependencies

The file depends on perf's metric expression language and on raw event definitions available elsewhere in the same perf PMU event database. Within this file, expressions reference core events such as `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `TOPDOWN.SLOTS`, `INT_MISC.CLEAR_RESTEER_CYCLES`, `IDQ_UOPS_NOT_DELIVERED.CORE`, and many load/store, branch, TLB, and machine-clear events.

It also depends on uncore event names from Sierra Forest event tables, including CHA events such as `UNC_CHA_TOR_INSERTS.*`, IIO events such as `UNC_IIO_DATA_REQ_OF_CPU.*`, memory-controller events such as `UNC_M2M_IMC_READS.*` and `UNC_M2M_IMC_WRITES.*`, PCU events such as `UNC_P_POWER_STATE_OCCUPANCY_CORES_*`, and UPI events such as `UNC_UPI_TxL_FLITS.ALL_DATA`.

Synthetic or external perf symbols include `duration_time`, `msr@tsc@`, cstate event aliases, `#num_packages`, `#EBS_Mode`, `#SMT_on`, and `#SYSTEM_TSC_FREQ`.

## Integration Points

This file integrates with the rest of the Sierra Forest PMU event set by providing user-level formulas above the raw JSON event files. It is especially tied to:

- CPU core event files that define architectural and model-specific instruction, cycle, TLB, branch, and top-down events.
- `uncore-cache.json` for CHA transaction, LLC, and I/O-to-cache measurements.
- Sierra Forest memory and I/O uncore files for M2M, IIO, PCU, and UPI bandwidth/utilization components.
- Perf metric group presentation, where `MetricGroup` controls discovery through commands such as metric listing and group selection.

The file also functions as a compatibility layer between hardware counter names and human-readable performance questions: residency, CPI, memory bandwidth, NUMA locality, I/O miss rate, top-down bottleneck percentage, and arithmetic intensity.

## Risks

Expression fragility is the main risk. A typo in a referenced event name, unit alias, helper variable, or escaped event name can make a metric unavailable or silently misleading. Several metrics combine counters from different PMUs, so scheduling constraints, multiplexing, or unavailable uncore units can affect accuracy.

Division by zero is another risk for ratios such as miss percentages, per-instruction rates, and bandwidth normalized by `duration_time`; the expression language includes helpers like `d_ratio(...)` in some places, but not every division is explicitly guarded. Hardware topology assumptions also matter: package scaling with `#num_packages`, SMT-dependent formulas, cstate availability, and UPI or I/O presence can differ across systems.

The top-down formulas encode model-specific constants and relationships. Changes to Sierra Forest event semantics, slot accounting, or perf's metric parser could invalidate derived percentages even if the JSON remains syntactically valid.

## Test/Build Signals

The strongest local signal is JSON validity and schema compatibility with perf's PMU event generator. `jq length` reports 142 metric records, and the observed keys are `BriefDescription`, `MetricExpr`, `MetricGroup`, `MetricName`, `MetricThreshold`, `MetricgroupNoGroup`, `PublicDescription`, and `ScaleUnit`.

Build-time validation should come from perf's pmu-events generation path, which parses metric expressions and cross-checks event references against available PMU event tables. Runtime validation is obtained by listing Sierra Forest metrics in perf and sampling representative groups such as `Power`, `Summary`, `Flops`, `load_store_bound`, and `TopdownL1;tma_L1_group` on matching hardware.
