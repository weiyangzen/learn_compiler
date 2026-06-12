# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_z196/extended.json

## Purpose
This file defines the z196 extended CPU-M-CF event set. It adds cache sourcing, TLB miss/write, L2 store, and local/off-book memory-source counters beyond the basic cycle and instruction counters.

## Important APIs/Data Structures
The file contains 24 event objects. Each object follows the PMU event schema with `Unit`, `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`, and every entry uses `CPU-M-CF`. Event families include L1 data/instruction cache sourcing from L2, L3, L4, and local memory; `DTLB1` and `ITLB1` miss/write counters; `TLB2` page-table and CRSTE write counters; and `L2C_STORES_SENT`.

## Control Flow
There is no internal code path. Perf's generator parses the JSON and emits event metadata. At runtime, the perf event resolver maps aliases to CPU-M-CF event codes for the z196 model.

## Dependencies
The data depends on z196 extended counter availability. It also depends on the same event schema used by the neighboring s390 PMU files. Consumers that compare z196 with later models must account for model-specific naming and event availability, because later files use additional cache-source and transaction events.

## Integration Points
These events integrate into perf's z196 event map and are visible through standard perf event listing and selection. They complement the basic z196 events and enable memory-hierarchy analysis, especially around L1 cache directory writes and translation behavior.

## Risks
Several names differ only by instruction versus data cache or on-book versus off-book source. The event-code range is sparse, so code uniqueness must be checked explicitly. Model-to-model assumptions are risky: names shared with zec12 or z17 may not have identical surrounding coverage.

## Test/Build Signals
Expected checks include valid JSON, 24 objects, unique event names, unique event codes within `CPU-M-CF`, and successful pmu-events generation. Manual review should focus on similarly named L1 source events and TLB write variants.
