# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/uncore-cache.json

## Purpose

This file defines Sandy Bridge CBOX uncore cache events. Its 25 records cover CBO cache lookups by request type and MESI state, plus cross-snoop response outcomes for hit, hit-modified, and miss cases from evictions, external requests, and cross-core requests.

## Important APIs and Data Structures

The file uses uncore event records with `Unit`, `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `PerPkg`. All records use `Unit: "CBOX"`, aligning them with the CBOX counter capacity in `counter.json`. `PerPkg: "1"` marks these as package-scoped uncore events rather than per-thread core events.

Major families are `UNC_CBO_CACHE_LOOKUP` and `UNC_CBO_XSNP_RESPONSE`.

## Control Flow

There is no executable control flow. The data flow is from CBOX unit metadata into perf uncore aliases. Consumers must select the CBOX PMU instance, respect the package scope, and schedule the event on the two generic CBOX counters declared by `counter.json`.

## Dependencies

The file depends directly on the `CBOX` unit definition in `counter.json`. It is related to core cache and offcore events in `cache.json`, but it observes package/uncore cache behavior rather than per-core demand and retired-memory behavior.

## Integration Points

These aliases provide socket/package-level cache-coherency and CBO lookup visibility. They integrate with uncore profiling workflows and complement core metrics that point to LLC, snoop, and offcore behavior. The `CBOX` unit string is the key integration contract with the local counter topology.

## Risks

Uncore scoping is the main risk. Treating these as core events would give wrong availability and aggregation behavior. The `PerPkg` field must be preserved so users do not interpret counts as per-thread or per-core. Since CBOX has only two generic counters in `counter.json`, large event groups may require multiplexing.

## Test and Build Signals

The file should parse as a JSON array of 25 objects. Validation should confirm every record has `Unit: "CBOX"`, `PerPkg: "1"`, valid selector fields, and `Counter` values compatible with the two generic CBOX counters declared in `counter.json`.
