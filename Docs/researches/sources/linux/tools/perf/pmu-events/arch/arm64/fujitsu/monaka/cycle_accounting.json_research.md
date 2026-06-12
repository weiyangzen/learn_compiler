# Research: sources/linux/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/cycle_accounting.json

## Purpose
`cycle_accounting.json` defines 24 Fujitsu Monaka perf PMU table entries for cycle-accounting counters that explain commit stalls and pipeline waiting time. In this file the entry mix is 24 raw/core events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `BriefDescription`, `EventCode`, `EventName`. Important names from the start of the table are:

- `LD_COMP_WAIT_L1_MISS` uses event code `0x0182`: This event counts every cycle that no instruction was committed because the oldest and uncommitted load/store/prefetch operation waits for L2 cache access..
- `LD_COMP_WAIT_L1_MISS_EX` uses event code `0x0183`: This event counts every cycle that no instruction was committed because the oldest and uncommitted integer load operation waits for L2 cache access..
- `LD_COMP_WAIT` uses event code `0x0184`: This event counts every cycle that no instruction was committed because the oldest and uncommitted load/store/prefetch operation waits for L1D cache, L2 cache, L3 cache and memory access..
- `LD_COMP_WAIT_EX` uses event code `0x0185`: This event counts every cycle that no instruction was committed because the oldest and uncommitted integer load operation waits for L1D cache, L2 cache, L3 cache and memory access..
- `LD_COMP_WAIT_PFP_BUSY` uses event code `0x0186`: This event counts every cycle that no instruction was committed due to the lack of an available prefetch port..
- `LD_COMP_WAIT_PFP_BUSY_EX` uses event code `0x0187`: This event counts the LD_COMP_WAIT_PFP_BUSY caused by an integer load operation..

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. At runtime perf exposes the resulting names as selectable events; the kernel PMU driver programs the encoded raw or architectural event selected by the user.

## Dependencies
The table depends on implementation-defined numeric event encodings. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for Fujitsu Monaka. Its event names become `perf list` aliases and `perf stat -e` selectors for the matching CPU or PMU. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
