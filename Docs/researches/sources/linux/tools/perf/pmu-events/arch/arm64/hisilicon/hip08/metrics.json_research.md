# Research: sources/linux/tools/perf/pmu-events/arch/arm64/hisilicon/hip08/metrics.json

## Purpose
`metrics.json` defines 33 HiSilicon Hip08 perf PMU table entries for derived perf metrics built from raw event aliases. In this file the entry mix is 33 metrics, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `BriefDescription`, `DefaultMetricgroupName`, `MetricExpr`, `MetricGroup`, `MetricName`, `PublicDescription`. Important names from the start of the table are:

- `frontend_bound` uses metric expression in metric group `Default;TopdownL1`: Frontend bound L1 topdown metric.
- `bad_speculation` uses metric expression in metric group `Default;TopdownL1`: Bad Speculation L1 topdown metric.
- `retiring` uses metric expression in metric group `Default;TopdownL1`: Retiring L1 topdown metric.
- `backend_bound` uses metric expression in metric group `Default;TopdownL1`: Backend Bound L1 topdown metric.
- `fetch_latency_bound` uses metric expression in metric group `TopdownL2`: Fetch latency bound L2 topdown metric.
- `fetch_bandwidth_bound` uses metric expression in metric group `TopdownL2`: Fetch bandwidth bound L2 topdown metric.

Metric groups represented here include `TopdownL3` (23), `TopdownL2` (6), `Default;TopdownL1` (4). Expressions reference event or metric aliases such as `CPU_CYCLES`, `FETCH_BUBBLE`, `INST_RETIRED`, `INST_SPEC`, `BR_MIS_PRED`, `EXE_STALL_CYCLE`, `MEM_STALL_ANYLOAD`, `L2I_TLB`, `L2I_TLB_REFILL`, `L2I_CACHE`.

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. Entries with `MetricExpr` are evaluated by perf after collecting their referenced counters; grouping fields control how they appear in metric listings.

## Dependencies
The table depends on metric expressions depending on named PMU events and, in some cases, other metric aliases. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for HiSilicon Hip08. Its metric names become higher-level `perf stat -M` or metric-group entries that summarize lower-level counters. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Metric expressions are fragile because renamed events, missing counters, or denominator-zero cases change or suppress derived results. Long public descriptions should remain consistent with short descriptions so generated documentation and `perf list` output do not diverge. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; metric expressions resolve all referenced aliases; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
