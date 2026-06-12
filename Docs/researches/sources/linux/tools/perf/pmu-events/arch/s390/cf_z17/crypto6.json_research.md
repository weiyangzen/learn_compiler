# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_z17/crypto6.json

## Purpose
This JSON file defines the z17 CPU Measurement Counter Facility crypto-six event set for perf. It exposes hardware counters for cryptographic engines attached to the CPU, covering PRNG, SHA, DEA, AES, and ECC activity. The file is declarative data: it gives perf stable event aliases, numeric event codes, units, and descriptions so users can select these counters through perf tools.

## Important APIs/Data Structures
The top-level structure is an array of 20 event objects. Every object uses the same PMU event schema fields: `Unit`, `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`. `Unit` is always `CPU-M-CF`, so these entries target the s390 CPU measurement counter facility. `EventCode` values are decimal strings from `64` through `83`. `EventName` is the user-facing alias used by perf, with groups for function counts, cycle counts, blocked function counts, and blocked cycle counts.

## Control Flow
There is no runtime control flow in the file. The effective flow is data ingestion: perf's PMU event table build step reads the JSON array, validates each object, emits event table data, and later resolves user event names to the listed `Unit` and `EventCode` pairs. At runtime, selecting an alias such as `AES_CYCLES` or `ECC_BLOCKED_CYCLES_COUNT` programs the corresponding CPU-M-CF counter.

## Dependencies
The file depends on the perf pmu-events JSON schema and on s390 CPU-M-CF support for these event codes. Its semantics depend on z17 hardware counter definitions. It also depends on consistent naming with any metrics or documentation that refer to these crypto event aliases.

## Integration Points
The event aliases integrate with `perf list`, `perf stat`, and generated PMU event tables for the s390 z17 model. They complement the larger z17 event-set files by adding the crypto-six counter block. Downstream users can combine the function and cycle counters to reason about crypto engine utilization and blocking.

## Risks
The main risk is name or code drift from the hardware specification, especially because the ECC events use a `*_COUNT` suffix while the older PRNG/SHA/DEA/AES events do not. Decimal event-code strings must remain unique in the z17 CPU-M-CF namespace. Confusing function counters with cycle counters would produce misleading rates.

## Test/Build Signals
Useful checks are JSON parsing, pmu-events table generation, duplicate event-name detection, and `perf list` visibility on an s390 build with z17 tables enabled. A targeted smoke test can verify that all 20 entries have `Unit=CPU-M-CF` and required event fields.
