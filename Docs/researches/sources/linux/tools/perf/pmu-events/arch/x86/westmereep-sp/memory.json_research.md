# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-sp/memory.json

## Purpose

This file defines 67 Westmere-EP SP memory PMU events, all under the `OFFCORE_RESPONSE` family. The table focuses on request-type by response-location combinations for DRAM and LLC-miss analysis.

## Important APIs/Data Structures

The file is a JSON array of event objects with `BriefDescription`, `Counter`, `EventCode`, `EventName`, `MSRIndex`, `MSRValue`, `SampleAfterValue`, and `UMask`. All entries use event codes `0xB7, 0xBB`, MSR indexes `0x1a6,0x1a7`, and `UMask` `0x1`.

## Control Flow

There is no executable flow. Consumers iterate all offcore-response entries and program both the event selector and the offcore response filter MSR. Event names combine request classes such as `ANY_DATA`, `DEMAND_IFETCH`, `PF_RFO`, and `PREFETCH` with response classes such as `ANY_DRAM`, `ANY_LLC_MISS`, `LOCAL_DRAM`, and `REMOTE_DRAM`.

## Dependencies

The data depends on Westmere-EP SP offcore response MSR semantics. Unlike the DP memory file, this SP table has no `MISALIGN_MEM_REF.STORE` entry and uses `LOCAL_DRAM`/`REMOTE_DRAM` plus `ANY_DRAM` response labels.

## Integration Points

Perf can use these names for SP offcore memory traffic attribution, especially for local versus remote DRAM, LLC misses, read-for-ownership, prefetch, writeback, and instruction-fetch requests. It complements the much broader SP cache file, which contains additional cache and offcore response filters.

## Risks

All entries are MSR-filtered events, so missing or altered `MSRValue` fields would silently change the counted response class. DP and SP memory files differ in event names and filter values; blindly copying names across variants would produce incorrect model coverage.

## Test/Build Signals

Validation should confirm 67 entries, all named `OFFCORE_RESPONSE.*`, and presence of `MSRIndex` and `MSRValue` on every object. Generated perf tables should preserve uppercase hexadecimal values where present and expose local/remote DRAM names distinctly.
