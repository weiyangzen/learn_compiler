# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/skx-metrics.json

## Purpose

`skx-metrics.json` is the Skylake Xeon metric table used by Linux `perf` PMU event tooling. It declares derived metrics for the `skylakex` x86 PMU model, including power residency, CPU frequency/utilization, cache and TLB miss rates, memory and I/O bandwidth, NUMA locality, UPI bandwidth, TSX activity, SMI impact, and Intel Top-Down Microarchitecture Analysis (TMA) ratios.

The file is data, not executable code. Its main job is to map user-visible `MetricName` values to `MetricExpr` formulas that `perf stat` and the generated PMU event tables can parse, schedule, evaluate, group, threshold, and display.

## Important APIs and Data Structures

The top-level structure is a JSON array with 275 metric objects. Objects use the perf PMU metrics schema:

- `MetricName`: stable identifier exposed to perf users, such as `cpi`, `memory_bandwidth_total`, `tma_frontend_bound`, `tma_backend_bound`, `tma_retiring`, and `upi_data_receive_bw`.
- `MetricExpr`: arithmetic expression over architectural, core, uncore, MSR, cstate, and synthetic perf variables. Examples include event ratios, bandwidth formulas scaled by `duration_time`, topdown slot formulas over `tma_info_thread_slots`, and conditional forms such as `has_event(...)` and `... if #SMT_on else ...`.
- `MetricGroup`: semicolon-delimited grouping tags for discovery and presentation, including `TopdownL1`, `TopdownL2`, `tma_L*_group`, `Power`, `SoC`, `Mem`, `MemoryBW`, `MemoryTLB`, `FetchLat`, `FetchBW`, `Backend`, `Frontend`, `Retire`, `HPC`, `SMT`, `OS`, `transaction`, and `smi`.
- `ScaleUnit`: display scaling for percentages, per-instruction ratios, GHz, MB/s, nanoseconds, SMI counts, and TSX cycle-per-transaction/elision metrics.
- `BriefDescription` and `PublicDescription`: short and longer user-facing explanations for metric documentation.
- `MetricThreshold`: perf metric threshold expressions for highlighting suspicious values. There are 146 thresholded metrics, especially under TMA.
- `MetricConstraint`: scheduling constraints. This file uses `NO_GROUP_EVENTS` and `NO_GROUP_EVENTS_NMI`.
- `MetricgroupNoGroup`: metadata for topdown hierarchy placement, used by selected topdown level metrics.

## Control Flow

The runtime flow is driven by perf's PMU event pipeline. Build-time tooling reads this JSON with the other architecture PMU files and emits C tables. At runtime, perf selects the `skylakex` table for matching CPUs, expands requested metric groups or metric names, parses each `MetricExpr`, schedules the referenced PMU events subject to constraints, collects counts, and evaluates formulas for display.

The metric hierarchy is mostly declarative. TMA level-1 metrics such as `tma_frontend_bound`, `tma_bad_speculation`, `tma_backend_bound`, and `tma_retiring` form the root categories. Lower-level `tma_*` metrics refine those categories into branch misprediction, machine clear, fetch latency, fetch bandwidth, core bound, memory bound, L1/L2/L3/DRAM bound, ports utilization, floating-point, and TLB subcauses. Helper metrics named `tma_info_*` provide intermediate quantities like thread slots, CPU utilization, memory latency, branch mix, instruction mix, and cache MPKI values.

Several expressions depend on perf expression language features rather than simple arithmetic: escaped event names inside PMU selectors, synthetic topology variables such as `#num_cores`, `#num_packages`, `#num_dies`, `#SMT_on`, and `#SYSTEM_TSC_FREQ`, and conditional availability checks such as `has_event(cycles\-t)`.

## Dependencies

The formulas depend on Skylake Xeon PMU event names and uncore PMUs:

- Core architectural and model events such as `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.REF_TSC`, `UOPS_ISSUED.ANY`, `UOPS_RETIRED.RETIRE_SLOTS`, `IDQ_UOPS_NOT_DELIVERED.CORE`, `INT_MISC.RECOVERY_CYCLES`, `MEM_LOAD_RETIRED.*`, `L2_RQSTS.*`, and `DTLB_*`/`ITLB_*` events.
- Uncore events from memory controllers, CHA, IIO, and UPI, including `UNC_M_CAS_COUNT.*`, `UNC_CHA_*`, `UNC_IIO_*`, and `UNC_UPI_*`.
- MSR and cstate pseudo-PMUs for TSC and C-state residency, such as `msr@tsc@`, `cstate_core@...@`, and `cstate_pkg@...@`.
- Perf expression variables and generated PMU metadata for topology, SMT state, elapsed time, and event availability.

The file also depends on the surrounding perf PMU event generator and parser accepting this JSON schema and the expression syntax used here.

## Integration Points

This file integrates with the `tools/perf/pmu-events` architecture database for x86. Its `skylakex` path scopes the metrics to Skylake Xeon/server CPUs, and perf uses the generated records for commands such as listing metrics, selecting metric groups, and reporting derived values in `perf stat`.

The metric groups are the primary user integration surface. Users can request high-level groups such as Topdown, Power, MemoryBW, SoC, SMT, OS, transaction, or individual metrics. The `MetricThreshold` fields integrate with perf's metric display logic by marking values that cross documented bottleneck heuristics. `MetricConstraint` fields integrate with event scheduling and avoid grouping events where multiplexing, NMI watchdog interaction, or PMU limitations would make the result unreliable.

## Risks

The main risk is semantic drift between event formulas and the actual Skylake Xeon PMU definitions. A typo in an event name, unit scale, topology divisor, or CHA/IIO/UPI selector can silently produce unavailable, multiplexed, or misleading metrics.

Topdown metrics are especially sensitive because many lower-level formulas depend on helper metrics and parent metrics. A small denominator problem in `tma_info_thread_slots`, `INST_RETIRED.ANY`, uncore clocks, or `duration_time` can cascade through many displayed values. Thresholds are heuristic, so changing them can alter bottleneck guidance without changing raw counts.

Uncore and socket-level metrics depend on platform topology and PMU availability. Formulas using `#num_dies`, `#num_packages`, CHA clocks, UPI flits, IIO parts, or memory-controller CAS counts may be invalid or incomplete on systems whose exposed PMUs differ from the expected Skylake Xeon server layout.

JSON escaping is another practical risk. PMU selector strings with `@...@`, escaped commas, escaped equals signs, and escaped hyphens must remain parseable by both JSON tooling and perf's expression parser.

## Test and Build Signals

Basic build signals are successful JSON parsing and successful generation of perf PMU event tables. A quick schema check should confirm that every object has `MetricName` and `MetricExpr`, and that optional fields remain valid JSON strings when present.

Useful perf-side signals include:

- `perf list metric` shows Skylake Xeon metrics and groups when running on or targeting the matching PMU map.
- `perf stat -M` accepts representative metrics such as `cpi`, `memory_bandwidth_total`, `tma_frontend_bound`, `tma_backend_bound`, `tma_retiring`, and `upi_data_receive_bw`.
- Metrics with `MetricConstraint` avoid invalid event grouping and do not report misleading values under NMI or grouping constraints.
- TMA top-level metrics produce plausible percentage partitions, and child metrics remain consistent with their parent categories.
- Bandwidth and latency metrics report sane units: MB/s for memory, I/O, and UPI bandwidth; ns for LLC miss latency; GHz for frequency; and percentages for residency, utilization, and topdown ratios.
