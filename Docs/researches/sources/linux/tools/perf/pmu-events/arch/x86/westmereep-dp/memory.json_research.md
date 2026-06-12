# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-dp/memory.json

## Purpose

This file defines 69 Westmere-EP DP memory-related PMU events. Most entries are offcore response filters that distinguish request type and DRAM/LLC response class; the file also includes `MISALIGN_MEM_REF.STORE` for misaligned store references.

## Important APIs/Data Structures

The top-level structure is a JSON array. Common event fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`. Offcore response entries add `MSRIndex` (`0x1a6,0x1a7`) and `MSRValue`; they share event codes `0xB7, 0xBB` and `UMask` `0x1`.

## Control Flow

There is no code path in the file itself. A consumer loads each object, programs the event select/umask, and for offcore events also writes the corresponding filter value to one of the offcore response MSRs. Event-name structure encodes request classes such as `ANY_DATA`, `ANY_IFETCH`, `DEMAND_RFO`, and `PREFETCH`.

## Dependencies

The data depends on Westmere-EP DP offcore-response semantics. The DP table uses response labels such as `ANY_DRAM_AND_REMOTE_FWD`, `OTHER_LOCAL_DRAM`, `REMOTE_DRAM`, and `ANY_LLC_MISS`; these are not the same labels as the SP memory file. Most entries use a sample period of `100000`.

## Integration Points

The file integrates with perf named events that need offcore filtering. It is especially relevant to memory-latency, NUMA/topology, LLC-miss, prefetch, RFO, writeback, and instruction-fetch traffic analysis on the DP variant.

## Risks

Offcore events are sensitive to `MSRValue` accuracy. A swapped local/remote value or a wrong combined response mask would produce plausible but misleading counts. The DP-specific `OTHER_LOCAL_DRAM` and `ANY_DRAM_AND_REMOTE_FWD` naming should not be normalized to the SP labels without checking the encoded filters.

## Test/Build Signals

Validation should confirm 69 entries, one non-offcore `MISALIGN_MEM_REF.STORE`, and 68 `OFFCORE_RESPONSE.*` entries with `MSRIndex` and `MSRValue`. JSON parsing and generated perf event tables should preserve comma-separated `EventCode` and `MSRIndex` values.
