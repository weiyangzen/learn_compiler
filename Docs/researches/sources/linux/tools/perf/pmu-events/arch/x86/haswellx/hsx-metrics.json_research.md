# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/hsx-metrics.json

## Purpose

`hsx-metrics.json` defines derived `perf stat -M` metrics for Intel Haswell-X/server systems. It converts raw core PMU events, uncore events, MSR pseudo-events, power events, topology variables, and tool-provided timing values into user-facing formulas for top-down microarchitecture analysis, memory and I/O bandwidth, NUMA locality, cache/TLB behavior, power residency, SMI accounting, SMT utilization, and summary IPC/CPI-style indicators.

## Important APIs and Data Structures

- The file is a JSON array of 162 metric objects.
- Every object has `MetricName`, `MetricExpr`, and `BriefDescription`.
- Optional metadata includes `PublicDescription`, `MetricGroup`, `ScaleUnit`, `MetricThreshold`, `MetricConstraint`, and `MetricgroupNoGroup`.
- `MetricExpr` is the central contract. It names raw events such as `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`, `MEM_LOAD_UOPS_RETIRED.*`, and `DTLB_*`; uncore events such as `UNC_M_CAS_COUNT.*`, `UNC_C_CLOCKTICKS`, and `cbox@UNC_C_TOR_*@`; pseudo-events such as `msr@tsc@`, `power@energy-pkg@`, and C-state residency events; and variables such as `duration_time`, `#SMT_on`, `#num_cores`, `#num_packages`, `#num_cpus`, `#num_dies`, and `#SYSTEM_TSC_FREQ`.
- Metric families include package/core C-state residency, uncore frequency, CPI/IPC, CPU utilization, TLB miss-per-instruction metrics, L1/L2/LLC miss and latency metrics, memory and I/O bandwidth, NUMA locality, QPI bandwidth, SMI metrics, top-down `tma_*` metrics, and `tma_info_*` helper metrics.
- `MetricGroup` values are often semicolon-separated and connect the metric to broad domains such as `Summary`, `Power`, `SoC`, `Mem`, `MemoryBW`, `Offcore`, `Pipeline`, and top-down groups such as `TopdownL1` through `TopdownL6`.

## Control Flow

There is no executable control flow in the JSON itself. The flow is declarative: perf's PMU event build process parses these records, generates metric tables, and later evaluates requested metrics by resolving event names and recursively expanding formula references.

Many formulas build a hierarchy. For example, high-level top-down metrics split pipeline slots into frontend bound, bad speculation, backend bound, and retiring, then lower-level metrics subdivide memory bound, core bound, fetch latency, fetch bandwidth, store bound, ports utilization, and other categories. Informational `tma_info_*` formulas act as reusable operands for both summary metrics and top-down diagnostics. Some formulas use conditionals for SMT-aware behavior, while constraints such as `NO_GROUP_EVENTS` or `NO_GROUP_EVENTS_SMT` tell perf that a metric should not be forced into a normal simultaneous event group.

## Dependencies

The formulas depend on the sibling Haswell-X event catalogs for pipeline, memory, cache, frontend, virtual-memory, floating-point, counter, and other core events. They also depend on Haswell-X uncore files for memory controller, CBo/TOR, QPI, power, and uncore clock events. Metric group names depend on `metricgroups.json` for descriptions. Runtime evaluation further depends on perf's metric-expression parser, topology variable provider, MSR and power PMU support, and availability of the expected Haswell-X PMUs.

Many metrics reference other metrics in the same file, so renaming or changing a low-level `tma_info_*` or `tma_*` metric can affect multiple higher-level formulas even when raw event definitions are unchanged.

## Integration Points

The file integrates with the `tools/perf/pmu-events` table generator and exposes Haswell-X metrics through `perf list`, `perf stat -M <metric>`, and group-oriented metric selection. It is the main bridge between the raw Haswell-X PMU event catalogs and user-facing performance diagnosis. It also integrates with metric group metadata by assigning each derived metric to user-visible groups used by top-down reports and summary views.

## Risks

The highest risk is silent analytical drift: formulas can be syntactically valid but produce wrong performance diagnoses if an event name, uncore opcode filter, topology scaling factor, SMT condition, or unit conversion is wrong. Division by zero can occur in idle or tiny workloads. Uncore-derived bandwidth and latency formulas are sensitive to socket, die, package, and CBo topology assumptions. Metrics that combine many events may multiplex or fail to schedule unless constraints are preserved. Power, SMI, C-state, and uncore metrics can also be unavailable on some kernels or systems even when the CPU family matches.

## Test and Build Signals

Useful build signals are valid JSON parsing and successful perf PMU event table generation. Consistency checks should verify that all raw events and semicolon-separated metric groups referenced by `MetricExpr` and `MetricGroup` resolve against the Haswell-X catalogs and `metricgroups.json`. Runtime validation should include `perf list` visibility and representative `perf stat -M` runs for `cpi`, `cpu_utilization`, `memory_bandwidth_total`, `UNCORE_FREQ`, `tma_frontend_bound`, `tma_backend_bound`, `tma_memory_bound`, and SMI or C-state metrics. Sanity signals include percentages staying in expected ranges, bandwidth units scaling as MB/s, and constrained metrics producing explicit scheduling or multiplexing behavior rather than unknown-event failures.
