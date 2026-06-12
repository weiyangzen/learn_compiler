# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/uncore-cache.json

## Purpose

`uncore-cache.json` is the Broadwell uncore PMU event table for LLC/CBox cache lookup and cross-core snoop-response events. It defines 16 package-level aliases used by perf to analyze last-level-cache state outcomes and CBox snoop behavior.

The file also defines `UNC_CLOCK.SOCKET`, a fixed uncore clock counter used as a timing reference for uncore measurements.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Every entry includes `EventName`, `EventCode`, `Counter`, `PerPkg`, and `Unit`.

Important event families:

- `UNC_CBO_CACHE_LOOKUP.*` has 11 entries for L3 lookup outcomes by request type and MESI state. Examples include `ANY_ES`, `ANY_I`, `ANY_M`, `ANY_MESI`, `READ_MESI`, and `WRITE_MESI`.
- `UNC_CBO_XSNP_RESPONSE.*` has 4 entries for cross-core snoop outcomes: `HITM_XCORE`, `HIT_XCORE`, `MISS_EVICTION`, and `MISS_XCORE`.
- `UNC_CLOCK.SOCKET` uses `Counter` `FIXED`, `EventCode` `0xff`, and `Unit` `cbox_0` to count UCLK cycles.

All entries are marked `PerPkg` `1`, reflecting package-level uncore accounting. The CBox programmable events use `Unit` `CBOX`; the fixed clock uses `Unit` `cbox_0`.

## Control Flow

There is no executable control flow. Perf parses the JSON and exposes uncore event aliases.

At runtime, selecting an event causes perf to bind the alias to the proper uncore PMU unit, program `EventCode` and `UMask` for CBox events or the fixed counter for `UNC_CLOCK.SOCKET`, and aggregate according to package-level uncore semantics.

## Dependencies

The file depends on Broadwell uncore PMU support, particularly CBox event boxes and the fixed uncore clock counter. It also depends on perf understanding `Unit` names and `PerPkg` semantics for uncore PMUs.

Unlike core events, these aliases do not use `SampleAfterValue`, `PEBS`, or thread-level counter semantics. They rely on uncore counter availability and package topology instead.

## Integration Points

The aliases integrate with LLC hit/miss, data sharing, snoop, and uncore-frequency analysis. Metrics can combine `UNC_CBO_CACHE_LOOKUP.*` with core memory events or offcore response events to distinguish local cache-state behavior from core-side demand streams.

`UNC_CLOCK.SOCKET` is an integration point for normalizing uncore event rates because it provides a package-level UCLK cycle count.

## Risks

The main risk is unit binding. If `Unit` values are wrong, perf may try to program the wrong uncore PMU or fail to expose the alias. The `CBOX` versus `cbox_0` distinction matters because regular CBox events and the fixed clock do not use identical counter routing.

Package-level aggregation can surprise users comparing these events with thread-level core events. Ratios that mix core and uncore counters must account for socket/package scope, multiplexing, and number of CBoxes.

MESI-state and snoop-response names are compact. A wrong `UMask` would still produce a count but attribute lookups to the wrong state or snoop outcome.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/broadwell/uncore-cache.json` reports 16 entries.
- All 16 entries include `PerPkg` and `Unit`.
- The event-family distribution is 11 `UNC_CBO_CACHE_LOOKUP`, 4 `UNC_CBO_XSNP_RESPONSE`, and 1 `UNC_CLOCK`.
- Perf generation should preserve uncore unit names and expose representative aliases in `perf list`, including `UNC_CBO_CACHE_LOOKUP.READ_MESI`, `UNC_CBO_XSNP_RESPONSE.HITM_XCORE`, and `UNC_CLOCK.SOCKET`.
