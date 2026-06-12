# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-memory.json

## Purpose

`uncore-memory.json` defines Emerald Rapids uncore memory PMU aliases for perf. It is a declarative event table, not executable code. The 403 entries cover HBM bridge and controller traffic, integrated memory controller traffic, directory behavior, direct-to-core/direct-to-UPI paths, prefetch CAMs, trackers, queues, command counts, refresh/precharge/activate behavior, PMM queue occupancy, sideband activity, power throttling, and HBM ECC/clock events.

## Important APIs/data structures

The top-level structure is a JSON array of PMU event objects. Observed fields are `BriefDescription`, `PublicDescription`, `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, `FCMask`, and `PortMask`.

The main data model is the perf PMU event schema:

- `EventName` is the perf alias, with major families such as `UNC_M2HBM_IMC_READS`, `UNC_M2HBM_IMC_WRITES`, `UNC_M2HBM_DIRECTORY_*`, `UNC_MCHBM_CAS_COUNT`, `UNC_MCHBM_PRE_COUNT`, `UNC_M_CAS_COUNT`, `UNC_M_PRE_COUNT`, `UNC_M_SB_*`, `UNC_M_RPQ_*`, and `UNC_M_WPQ_*`.
- `EventCode` and optional `UMask` encode the raw hardware selector and subevent mask.
- `Counter` constrains usable hardware counters, commonly `0,1,2,3`.
- `Unit` binds the alias to an uncore PMU instance: 175 entries use `M2HBM`, 67 use `MCHBM`, and 161 use `iMC`.
- `PerPkg: 1` marks package-scoped uncore accounting.
- `Experimental: 1` marks aliases whose semantics or support should be treated cautiously.
- `FCMask` and `PortMask` appear on selected M2HBM direct-path events to express additional uncore filters.

## Control flow

There is no in-file control flow. Perf's event tooling consumes the table as data:

1. The PMU event generator reads the Emerald Rapids JSON files.
2. Each object is translated into a generated alias entry keyed by `EventName`.
3. At runtime, `perf list` exposes these aliases for matching Emerald Rapids systems.
4. When a user selects an alias, perf programs the matching uncore PMU unit using the event code, mask, counter constraints, and package scope.

Variants are represented by repeated `EventCode` values with different `UMask` values and suffixes, for example channel-specific read/write aliases, directory state aliases, prefetch CAM outcomes, and read/write queue occupancy variants.

## Dependencies

The file depends on perf's PMU event JSON schema, the Emerald Rapids CPU model mapping, and kernel/perf support for the `M2HBM`, `MCHBM`, and `iMC` uncore PMUs. It also depends on Intel's hardware-defined meanings for event codes, masks, HBM channels, directory states, sideband queues, PMM queues, and package-level uncore counters.

## Integration points

This file integrates with the `tools/perf/pmu-events` generation path and with perf's alias lookup for Emerald Rapids. `Unit` selects the target uncore PMU device class, while `PerPkg` affects aggregation and interpretation across package-scoped devices. The memory events complement other Emerald Rapids event files by providing high-bandwidth memory, memory-controller, and queue-level observations that core cache or pipeline events cannot see.

Metrics, scripts, and users can combine these aliases to estimate memory bandwidth, read/write mix, channel pressure, queue occupancy, HBM command behavior, power throttling, directory hit/miss behavior, and direct path disable/override conditions.

## Risks

The file is large and highly repetitive, so copy/paste errors in `EventName`, `EventCode`, `UMask`, `Counter`, or channel suffixes are a major maintenance risk. Some aliases are marked experimental, and consumers should avoid treating those as stable cross-stepping interfaces without verification. Similar-looking M2HBM, MCHBM, and iMC aliases are easy to aggregate incorrectly because they are different PMU units with different hardware scopes. Text descriptions include specialized hardware terms and may not fully explain topology requirements, so valid counts can still be misinterpreted on systems without the relevant HBM, PMM, channel, or power state behavior.

## Test/build signals

Structural validation should parse the file as JSON and confirm an array of 403 event objects with the expected field names. Useful local checks include validating that `Unit` values are limited to `M2HBM`, `MCHBM`, and `iMC`, and that generated aliases remain unique. Build-level validation comes from perf PMU event table generation. Runtime validation requires Emerald Rapids hardware or a model-aware perf test environment, checking representative aliases from `UNC_M2HBM_IMC_*`, `UNC_MCHBM_CAS_COUNT.*`, `UNC_M_CAS_COUNT.*`, queue occupancy, sideband, and power-throttle families.
