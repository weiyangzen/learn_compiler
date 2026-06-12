# Research: sources/linux/tools/perf/pmu-events/arch/x86/knightslanding/memory.json

## Purpose

`memory.json` is the Knights Landing core PMU catalog for memory-ordering clears and offcore response filters by memory target. It exposes named perf events for DDR, MCDRAM, near/far memory, and selected non-DRAM responses across code reads, data reads, RFOs, prefetches, bus locks, partial reads, partial writes, and uncacheable code reads.

## Important APIs and Data Structures

- The file is a JSON array with 101 event records.
- Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, `SampleAfterValue`, and, for filtered offcore events, `MSRIndex` and `MSRValue`.
- `MACHINE_CLEARS.MEMORY_ORDERING` is the only non-offcore entry; it uses `EventCode` `0xC3`, `UMask` `0x2`, and counts machine clears from memory-ordering conflicts.
- The remaining 100 records are `OFFCORE_RESPONSE.*` events using `EventCode` `0xB7`, `UMask` `0x1`, `MSRIndex` `0x1a6,0x1a7`, and target-specific `MSRValue` filters.
- Target suffixes include `DDR`, `DDR_NEAR`, `DDR_FAR`, `MCDRAM`, `MCDRAM_NEAR`, `MCDRAM_FAR`, and `NON_DRAM`.
- Request classes include `ANY_CODE_RD`, `ANY_DATA_RD`, `ANY_PF_L2`, `ANY_READ`, `ANY_REQUEST`, `ANY_RFO`, `BUS_LOCKS`, `DEMAND_CODE_RD`, `DEMAND_DATA_RD`, `DEMAND_RFO`, `PARTIAL_READS`, `PARTIAL_WRITES`, `PF_L1_DATA_RD`, `PF_L2_CODE_RD`, `PF_L2_RFO`, `PF_SOFTWARE`, and `UC_CODE_READS`.

## Control Flow

The file is declarative. Perf parses the JSON records into PMU event tables. Runtime requests for memory-target events program the base offcore response event and the matching MSR filter. The naming convention expresses a two-dimensional matrix: request type before the last dot, and memory target after the last dot.

`MACHINE_CLEARS.MEMORY_ORDERING` follows the normal core event path and does not require offcore MSR setup. All other records rely on the offcore response control path, where `MSRValue` is the effective selector for DDR, MCDRAM, near, far, or non-DRAM response classes.

## Dependencies

The file depends on perf's x86 PMU JSON schema, Knights Landing offcore response MSRs `0x1a6` and `0x1a7`, and platform-specific DDR/MCDRAM classification. The near/far variants depend on Knights Landing memory topology and cluster configuration. The core counter restriction `Counter` `0,1` ties these events to the two generic core counters declared in `counter.json`.

## Integration Points

These events integrate with perf named-event listing, stat counting, and memory-analysis metrics that need to distinguish DDR from MCDRAM traffic. The file complements `cache.json`: `cache.json` describes many offcore cache/tile response outcomes, while `memory.json` describes where memory responses were served from.

## Risks

The offcore matrix is sensitive to incorrect `MSRValue` filters and to memory-mode/topology assumptions. Near/far and MCDRAM events may be unavailable, zero, or misleading on systems not configured with the expected Knights Landing memory modes. The request-class matrix is incomplete in places, so consumers should not assume every request type has every target suffix. Counter pressure and multiplexing can distort ratios because every event is limited to counters `0,1`.

## Test and Build Signals

`jq empty` validates the file as JSON. Build signals include successful event table generation and `perf list` entries for representative target filters such as `OFFCORE_RESPONSE.ANY_REQUEST.DDR`, `OFFCORE_RESPONSE.ANY_REQUEST.MCDRAM`, and `MACHINE_CLEARS.MEMORY_ORDERING`. Runtime checks on Knights Landing hardware should compare DDR- and MCDRAM-heavy workloads, verify that near/far filters behave plausibly under the configured memory mode, and check at least one offcore event for correct MSR programming.
