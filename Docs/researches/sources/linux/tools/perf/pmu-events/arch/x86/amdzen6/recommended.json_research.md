# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen6/recommended.json

## Purpose

This file defines the AMD Zen 6 recommended `perf stat` metrics as a JSON array of 48 derived metric records. It is not raw counter encoding data; it is a curated metric layer that names higher-level measurements such as branch misprediction rate, cache accesses per thousand instructions, L3 miss latency, TLB misses per thousand instructions, macro-op counts, and memory-controller bandwidth/command rates.

The file gives perf's PMU event tooling architecture-specific formulas that can be exposed by metric name and grouped by domains such as `branch_prediction`, `l1_dcache`, `l2_cache`, `l3_cache`, `tlb`, `decoder`, and `memory_controller`.

## Important APIs and Data Structures

The top-level structure is a JSON list. Each element is a perf metric object with these fields:

- `MetricName`: stable user-visible metric identifier, present on all 48 records.
- `BriefDescription`: concise description shown by perf metric listing/help, present on all records.
- `MetricExpr`: expression parsed by perf's metric expression engine, present on all records.
- `MetricGroup`: grouping tag used for metric discovery and selection, present on 45 records.
- `ScaleUnit`: output scaling and display unit, present on 43 records.
- `PerPkg`: package-level aggregation marker, present on the 9 memory-controller metrics.

The expressions reference named Zen 6 events and subevents, including `ex_ret_brn_misp`, `ex_ret_brn`, `ls_dispatch.all`, `l2_request_g1.*`, `l2_pf_*`, `l2_cache_req_stat.*`, `l3_lookup_state.*`, `l3_xi_sampled_latency*`, `ls_any_fills_from_sys.*`, `ls_dmnd_fills_from_sys.*`, `bp_l1_tlb_miss_l2_tlb_*`, `ls_l1_d_tlb_miss.*`, `ls_tlb_flush.*`, `de_no_dispatch_per_slot.*`, `ex_ret_mops`, and `umc_*`.

Several formulas use perf metric helper syntax such as `d_ratio(numerator, denominator)` for safe ratio-style calculations. Most per-thousand-instruction metrics divide by `instructions` and use `ScaleUnit: "1e3per_1k_instr"`, so the scale is encoded in the unit metadata rather than by multiplying the expression by 1000.

## Control Flow

There is no executable control flow in this file. Runtime flow is data driven:

1. The perf PMU events build/import path reads this architecture JSON with the other Zen 6 event files.
2. Each object is registered as a named metric.
3. When a user requests a metric or metric group, perf resolves `MetricExpr` dependencies to raw events or other built-in counters such as `instructions`.
4. Perf schedules the referenced events, collects counts, evaluates the expression, applies `ScaleUnit`, and prints the result.

The file's ordering groups related metrics in a readable progression: branch prediction, L1/L2/L3 cache behavior, op-cache miss ratio, L1 fill sources, TLB behavior, decoder/retirement metrics, and finally package memory-controller metrics.

## Dependencies

The metric records depend on the rest of the AMD Zen 6 PMU event catalog to define the raw event names used inside `MetricExpr`. Based only on this file's expressions, the strongest local dependencies are the event domains for branch retirement, load/store dispatch and fills, L2 request and prefetch state, L3 lookup and latency sampling, instruction/data TLB misses and flushes, decoder dispatch stalls, retired macro-ops, SSE/AVX transition stalls, and UMC memory-controller counters.

The file also depends on perf's metric expression parser supporting arithmetic, parentheses, field-qualified event names, `d_ratio`, constants such as the `* 10` latency conversion, and built-in aliases like `instructions`. The `PerPkg` flag on all `umc_*` metrics depends on perf honoring package-scope aggregation for memory-controller results.

## Integration Points

This file integrates with perf's x86 PMU events hierarchy under `arch/x86/amdzen6`. The visible integration surface is metric discovery by `MetricName` and metric selection by `MetricGroup`.

Important groups and coverage:

- `branch_prediction`: one branch misprediction rate metric.
- `l1_dcache`: 12 data-cache access and fill-source metrics.
- `l2_cache`: 12 L2 access, hit, and miss metrics split by source.
- `l3_cache`: 5 L3 access, miss, and read-miss-latency metrics.
- `tlb`: 5 instruction/data TLB miss and flush metrics.
- `decoder`: one macro-op dispatch metric.
- `memory_controller`: 9 package-level UMC utilization, command-rate, and bandwidth metrics.

Three metrics have no `MetricGroup`: `op_cache_fetch_miss_ratio`, `sse_avx_stalls`, and `macro_ops_retired`. They remain selectable by name but are less discoverable by group queries.

## Risks

The main correctness risk is formula drift from raw event definitions. Since this file references many event-name and subevent strings directly, a rename or semantic change in the raw AMD Zen 6 event JSON would silently break or distort derived metrics unless the metric parser catches unresolved terms.

Division-heavy formulas can produce undefined or misleading values when denominators are zero or undersampled. `d_ratio` is used for branch and op-cache ratios, but many other formulas divide directly by `instructions`, L3 latency request counts, memory clock counters, or UMC cycle-like events. Low-count workloads may therefore produce noisy results.

The L3 latency formulas multiply sampled latency by `10` and label the result with `ScaleUnit: "1ns"` while the descriptions say core clocks. That conversion is intentionally encoded in the formula, but it is a risk area if sampling units or clock assumptions differ across Zen 6 parts.

The memory-controller metrics are marked `PerPkg`; using them in per-core contexts or combining them with core PMU metrics may require careful aggregation to avoid confusing package-level bandwidth with per-thread behavior.

## Test and Build Signals

This file is valid JSON and can be parsed as a 48-element array. A focused validation signal is:

```sh
jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/amdzen6/recommended.json
```

Expected result from this research pass: `48`.

Other useful checks are to enumerate required fields with `jq`, verify that all `MetricExpr` identifiers resolve against the Zen 6 PMU event set during perf's pmu-events generation, and run perf metric listing on a build that includes this architecture data. Runtime smoke signals include `perf list metric` showing the grouped metrics and `perf stat -M branch_misprediction_rate` or a representative cache/TLB metric either collecting successfully on matching hardware or failing cleanly when the PMU is unavailable.
