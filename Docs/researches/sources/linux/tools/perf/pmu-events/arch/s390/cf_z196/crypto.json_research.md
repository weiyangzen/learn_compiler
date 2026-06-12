# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_z196/crypto.json

## Purpose
This file defines z196 CPU-M-CF crypto counters for perf. It exposes PRNG, SHA, DEA, and AES function, cycle, blocked-function, and blocked-cycle counters.

## Important APIs/Data Structures
The file is an array of 16 event records using `Unit`, `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`. All entries use `Unit=CPU-M-CF`. Event codes run from `64` to `79`. The event families are `PRNG_*`, `SHA_*`, `DEA_*`, and `AES_*`, each represented by function count, cycle count, blocked function count, and blocked cycle count.

## Control Flow
Perf consumes the file as declarative event data. Build-time generation converts the JSON records into static event tables. Runtime selection of an alias such as `SHA_BLOCKED_CYCLES` causes perf to program the matching CPU-M-CF event code.

## Dependencies
The file depends on z196 hardware definitions for the crypto counter block and on perf's PMU event schema. The descriptions refer to DEA/AES/SHA coprocessor busy and blocked conditions, so the correctness of the file is tied to hardware accounting rather than software logic.

## Integration Points
The aliases integrate with z196 perf event discovery and collection. They pair with the z196 basic and extended files to provide a fuller CPU-M-CF event map. Users can combine function and cycle counters to estimate crypto engine cost and contention.

## Risks
The risk profile is mostly data accuracy: event-code drift, typoed event names, or mismatched descriptions would make perf output misleading. The blocked-function and blocked-cycle names are close enough that copy/paste errors would be easy to miss. Unlike z17 crypto-six, this file does not include ECC counters.

## Test/Build Signals
Validation should cover JSON parseability, required fields, event-code uniqueness, and `CPU-M-CF` unit consistency. Perf event generation and representative `perf list` output are the expected build and integration signals.
