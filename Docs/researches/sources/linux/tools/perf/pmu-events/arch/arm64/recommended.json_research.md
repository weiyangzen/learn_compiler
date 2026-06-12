# Research: sources/linux/tools/perf/pmu-events/arch/arm64/recommended.json

## Purpose
This file defines 76 generally recommended Arm64 PMU events for perf. It gives architecture-wide event names and codes for cache, TLB, bus, memory, unaligned access, exclusive access, speculative operation, branch, barrier, exception, release-consistency, and L3 cache activity.

## Important APIs/data structures
Each JSON object uses `EventName`, `EventCode`, `BriefDescription`, and `PublicDescription`. Representative event names include `L1D_CACHE_RD`, `L1D_CACHE_WR`, `L1D_CACHE_REFILL_RD`, `L2D_CACHE_REFILL_WR`, `BUS_ACCESS_RD`, `MEM_ACCESS_WR`, `UNALIGNED_LD_SPEC`, `LDREX_SPEC`, `STREX_FAIL_SPEC`, `BR_INDIRECT_SPEC`, `EXC_IRQ`, `RC_LD_SPEC`, and `L3D_CACHE_REFILL_RD`.

## Control flow
Perf's pmu-events generator treats this file as a shared Arm64 source of recommended aliases. CPU-specific Arm64 event directories can coexist with this table, and generated perf tables allow users to request these common names even when platform-specific files add deeper vendor events.

## Dependencies
The file depends on Arm PMU architectural event encodings remaining stable for the listed event names. It also depends on perf's JSON schema for standard named events and on map selection logic that makes recommended Arm64 entries available to relevant Arm64 PMUs.

## Integration points
The recommended events are a baseline for higher-level metrics and for comparison across Arm64 vendors. They integrate with vendor directories such as NVIDIA T410 and Thead Yitian710 by providing common names for cache, branch, memory, and exception behavior.

## Risks
The file is architecture-wide, so using an event on hardware that does not implement the corresponding code may fail or produce unsupported-event behavior. Because these names are common analysis vocabulary, incorrect codes or descriptions would have broad impact across Arm64 perf users.

## Test/build signals
Signals include successful JSON parsing, generated table compilation, and `perf list` visibility for the recommended names on Arm64. Tests should catch duplicate aliases, malformed event codes, and metric expressions elsewhere that reference missing recommended event names.
