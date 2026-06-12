# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/uncore-cache.json

## Purpose

This JSON file defines Skylake client uncore cache events for Linux `perf`. It focuses on last-level cache C-box behavior: cache lookups by access type and MESI state, cross-snoop response outcomes, and a fixed uncore clock counter.

The file contains 15 event records. It gives perf symbolic event names for package-level LLC observations that are not represented by ordinary per-core PMU events.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. The relevant fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, and `PublicDescription`.

The main event families are `UNC_CBO_CACHE_LOOKUP.*`, `UNC_CBO_XSNP_RESPONSE.*`, and `UNC_CLOCK.SOCKET`. `UNC_CBO_CACHE_LOOKUP` records share event code `0x34` and vary `UMask` to distinguish read, write, any request, and MESI-state combinations. The C-box lookup counters are constrained to counters `0,1` and use unit `CBOX`. `UNC_CLOCK.SOCKET` uses event code `0xff`, counter `FIXED`, and unit `cbox_0` to count UCLK cycles.

## Control Flow

The file has no procedural control flow. Perf's build-time PMU event tooling parses the event array and emits generated tables. At runtime, CPU model selection chooses the Skylake event map, and a user-visible event such as `UNC_CBO_CACHE_LOOKUP.READ_MESI` resolves to its event code, mask, unit, package scope, and counter constraint.

The practical flow for collection is uncore-unit selection first, then event programming on the matching C-box or fixed uncore clock PMU. `PerPkg` marks these events as package-scope counts rather than per-thread counts.

## Dependencies

The definitions depend on perf's pmu-events JSON schema and on the x86 uncore PMU backend understanding `Unit` values such as `CBOX` and `cbox_0`, fixed uncore counters, package scoping, and C-box counter constraints.

Metrics or user workflows that compute LLC lookup rates, snoop response ratios, or uncore frequency can depend on these names. The fixed `UNC_CLOCK.SOCKET` event is a timing baseline for uncore-rate calculations.

## Integration Points

These events integrate with `perf list`, `perf stat -e`, and higher-level metric expressions that need package-level LLC/cache-slice information. They complement the core cache events by exposing C-box cache-state and snoop behavior from the uncore side.

The `Unit` and `PerPkg` fields are key integration points with perf's event scheduler: the event must be assigned to the correct uncore PMU instance, and reported counts need package-level interpretation.

## Risks

A common risk is misinterpreting uncore counts as per-core or per-thread values. `PerPkg` records aggregate at package scope, and systems with multiple packages or C-box instances require careful aggregation. Another risk is counter pressure: most C-box events are limited to counters `0,1`, so several simultaneous uncore cache events may require multiplexing.

Semantic risk is concentrated in the `UMask` values. The lookup family shares one event code, so a wrong mask silently changes the requested MESI or access-type class. The `cbox_0` fixed-clock record also assumes perf maps the fixed counter to the intended socket clock source.

## Test/Build Signals

Source validation is successful JSON parsing and a 15-record array with C-box lookup, snoop-response, and clock records. Build validation is successful perf pmu-events generation with accepted `CBOX` and `cbox_0` units.

Runtime smoke tests on matching Skylake hardware include `perf stat -e UNC_CBO_CACHE_LOOKUP.ANY_MESI,UNC_CBO_CACHE_LOOKUP.READ_MESI` and `perf stat -e UNC_CLOCK.SOCKET`. A useful integration signal is that `perf list` displays the events under the Skylake uncore PMU rather than as core events.
