# Research: sources/linux/tools/perf/pmu-events/arch/arm64/nvidia/t410/metrics.json

## Purpose
`metrics.json` defines 103 NVIDIA T410 perf PMU table entries for derived perf metrics built from raw event aliases. In this file the entry mix is 103 metrics, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `BriefDescription`, `MetricExpr`, `MetricGroup`, `MetricName`, `ScaleUnit`. Important names from the start of the table are:

- `backend_bound` uses metric expression in metric group `TopdownL1`: This metric is the percentage of total slots that were stalled due to resource constraints in the backend of the processor..
- `backend_busy_bound` uses metric expression in metric group `Topdown_Backend`: This metric is the percentage of total cycles stalled in the backend due to issue queues being full to accept operations for execution..
- `backend_cache_l1d_bound` uses metric expression in metric group `Topdown_Backend`: This metric is the percentage of total cycles stalled in the backend due to memory access latency issues caused by L1 D-cache misses..
- `backend_cache_l2d_bound` uses metric expression in metric group `Topdown_Backend`: This metric is the percentage of total cycles stalled in the backend due to memory access latency issues caused by L2 D-cache misses..
- `backend_core_bound` uses metric expression in metric group `Topdown_Backend`: This metric is the percentage of total cycles stalled in the backend due to backend Core resource constraints not related to instruction fetch latency issues caused by memory access compo....
- `backend_core_rename_bound` uses metric expression in metric group `Topdown_Backend`: This metric is the percentage of total cycles stalled in the backend as the rename unit registers are unavailable..

Metric groups represented here include `Topdown_Backend` (9), `Operation_Mix` (9), `Topdown_Frontend` (8), `L1I_Prefetcher_Effectiveness` (7), `L1D_Prefetcher_Effectiveness` (7), `L2_Prefetcher_Effectiveness` (7). Expressions reference event or metric aliases such as `CPU_SLOT`, `STALL_SLOT_BACKEND`, `STALL_BACKEND`, `STALL_BACKEND_BUSY`, `STALL_BACKEND_L1D`, `STALL_BACKEND_MEM`, `STALL_BACKEND_CPUBOUND`, `STALL_BACKEND_RENAME`, `STALL_BACKEND_MEMBOUND`, `STALL_BACKEND_ST`.

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. Entries with `MetricExpr` are evaluated by perf after collecting their referenced counters; grouping fields control how they appear in metric listings.

## Dependencies
The table depends on metric expressions depending on named PMU events and, in some cases, other metric aliases. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for NVIDIA T410. Its metric names become higher-level `perf stat -M` or metric-group entries that summarize lower-level counters. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Metric expressions are fragile because renamed events, missing counters, or denominator-zero cases change or suppress derived results. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; metric expressions resolve all referenced aliases; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
