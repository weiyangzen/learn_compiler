# Research: sources/linux/tools/perf/pmu-events/arch/arm64/hisilicon/hip09/sys/uncore-cpa.json

## Purpose
`uncore-cpa.json` defines 11 HiSilicon Hip09 perf PMU table entries for HiSilicon CPA system uncore counters and bandwidth metrics. In this file the entry mix is 9 uncore events, 2 metrics, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `BriefDescription`, `Compat`, `ConfigCode`, `EventName`, `MetricExpr`, `MetricGroup`, `MetricName`, `Unit`. Important names from the start of the table are:

- `cpa_cycles` uses config code `0x00` on unit `hisi_sicl,cpa`: count of CPA cycles.
- `cpa_p1_wr_dat` uses config code `0x61` on unit `hisi_sicl,cpa`: Number of write ops transmitted by the P1 port.
- `cpa_p1_rd_dat` uses config code `0x62` on unit `hisi_sicl,cpa`: Number of read ops transmitted by the P1 port.
- `cpa_p1_rd_dat_64b` uses config code `0x3` on unit `hisi_sicl,cpa`: Number of read ops transmitted by the P1 port which size is 64 bytes.
- `cpa_p1_rd_dat_32b` uses config code `0x4` on unit `hisi_sicl,cpa`: Number of read ops transmitted by the P1 port which size is 32 bytes.
- `cpa_p0_wr_dat` uses config code `0xE1` on unit `hisi_sicl,cpa`: Number of write ops transmitted by the P0 port.

Metric groups represented here include `CPA` (2).

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. Entries with `ConfigCode` bind an event name to an uncore PMU unit so `perf list` and `perf stat` can address the right device type. Entries with `MetricExpr` are evaluated by perf after collecting their referenced counters; grouping fields control how they appear in metric listings.

## Dependencies
The table depends on metric expressions depending on named PMU events and, in some cases, other metric aliases; uncore PMU unit names `hisi_sicl,cpa`. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for HiSilicon Hip09. Its metric names become higher-level `perf stat -M` or metric-group entries that summarize lower-level counters. The `Unit` field connects these aliases to uncore devices rather than core PMU counters. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Metric expressions are fragile because renamed events, missing counters, or denominator-zero cases change or suppress derived results. Uncore entries must keep `Unit`, `Compat`, and config values aligned with the corresponding hardware PMU instance. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; metric expressions resolve all referenced aliases; generated uncore aliases retain the expected `Unit` and optional `Compat` filters; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
