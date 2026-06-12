# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_zec12/extended.json

## Purpose
This file defines zEC12 extended CPU-M-CF events for perf. It covers L1/TLB activity, cache-line sourcing from L2/L3/L4/memory locations, and transactional execution counters.

## Important APIs/Data Structures
The file is a 35-entry event array. Each entry has `Unit`, `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`, with `Unit=CPU-M-CF`. Important families include `DTLB1_*`, `ITLB1_*`, `TLB2_*`, `L1D_*_SOURCED_WRITES`, `L1I_*_SOURCED_WRITES`, and transaction events such as `TX_NC_TEND`, `TX_C_TEND`, `TX_NC_TABORT`, `TX_C_TABORT_NO_SPECIAL`, and `TX_C_TABORT_SPECIAL`.

## Control Flow
Perf consumes the file as static event metadata. Build-time generation converts each JSON object into lookup data. Runtime event selection resolves aliases to zEC12 CPU-M-CF event codes. The transaction metric file depends on several of these event aliases for derived transaction counts.

## Dependencies
The file depends on zEC12 CPU-M-CF extended counter definitions and perf's schema. The transaction metric file depends on the transaction aliases in this file. Cache-sourcing analysis depends on using these counters together with basic L1 directory-write counters from the zEC12 basic file.

## Integration Points
The file integrates with the zEC12 perf event map and provides event aliases visible through `perf list`. It is the raw-event source for the zEC12 `transaction` metric. It also forms a bridge between earlier z196-style extended counters and later z17 extended coverage, though each model has distinct names and event availability.

## Risks
The transaction metric is sensitive to the exact `TX_*` names. Similar cache-source names differ by data/instruction cache, chip/book location, and intervention status, making manual edits risky. Event codes are sparse decimal strings, so duplicate-code checks are important.

## Test/Build Signals
Useful signals include valid JSON, all required fields, 35 entries, unique event names, and successful pmu-events generation. Metric parsing for `cf_zec12/transaction.json` should also be checked after changing this file.
