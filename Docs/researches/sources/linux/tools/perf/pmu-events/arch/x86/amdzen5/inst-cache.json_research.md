# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/inst-cache.json

## Purpose

`inst-cache.json` is the AMD Zen 5 perf PMU event table for instruction cache and op cache. It contains 12 raw event aliases covering instruction-cache fills, Fetch IBS tagging/filtering/validity, instruction-cache hit/miss, op-cache hit/miss, and system-fill sources.

This file is declarative data rather than executable code. Its role is to let Linux `perf` expose architecture-specific hardware events by stable names instead of making users or metric authors program raw event-code and mask values directly.

## Important APIs/data structures

- Top-level structure: a JSON array of 12 event objects.
- Observed keys: `BriefDescription`, `EventCode`, `EventName`, `UMask`.
- Public aliases live in `EventName`; representative aliases are `ic_cache_fill_l2`, `ic_cache_fill_sys`, `ic_fetch_ibs_events.fetch_tagged`, `ic_fetch_ibs_events.sample_discarded`, `ic_fetch_ibs_events.sample_filtered`, `ic_fetch_ibs_events.sample_valid`.
- Hardware selectors live in `EventCode`; common code spellings are `0x188` (4), `0x18e` (3), `0x28f` (3), `0x82` (1), `0x83` (1).
- PMU unit distribution: `core` (12). Missing `Unit` means the normal core PMU path in these files.
- Description coverage is 12 `BriefDescription` entries and 0 `PublicDescription` entries.
- Mask/package metadata coverage is 10 `UMask` entries, 0 `RdWrMask` entries, and 0 `PerPkg` entries.
- Main event-name families include `ic_fetch_ibs_events` (4), `ic_tag_hit_miss` (3), `op_cache_hit_miss` (3), `ic_cache_fill` (2).

## Control flow

The file has no local branches, functions, or runtime loop. Perf supplies the effective flow: the pmu-events generator parses the array, emits compiled event metadata, and the runtime perf command indexes aliases by `EventName`.

When a user selects an alias, perf resolves the entry's `EventCode`, optional `UMask`, optional `RdWrMask`, `Unit`, and package metadata, then programs the matching PMU counter. Metric JSON files can also reference the same aliases inside `MetricExpr` strings, so these event names become dependencies for higher-level formulas.

## Dependencies

- perf `tools/perf/pmu-events` JSON ingestion and generated event-table tooling.
- AMD Zen 5 PMU event encoding for the instruction cache and op cache domain.
- The perf runtime resolver that maps an alias to event code, mask fields, PMU unit, and package scope.
- Unit-mask handling through `UMask` for subevents and aggregate aliases.

## Integration points

This file integrates with `tools/perf/pmu-events/arch/x86/amdzen5` as one domain table in the Zen event model. It feeds `perf list`, direct `perf stat -e <event>` collection, and any Zen metric file that names these aliases.

The main integration use case is instruction-fetch and op-cache locality analysis. Unit metadata is the boundary between core and uncore collection paths; entries using `DFPMC`, `L3PMC`, or `UMCPMC` must be routed to those PMU units, while core entries rely on the CPU PMU.

## Risks

- Event names are exact user-facing and metric-facing APIs; a spelling change can break `perf stat -e` usage or derived `MetricExpr` references.
- Aliases that share an event code depend on masks and unit metadata for their meaning, so code-only validation is insufficient.
- IBS-related events describe fetch-sampling state, not simple cache accesses.
- Generation-specific naming changes affect metric expressions that reference these aliases.

## Test/build signals

- `jq length sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/inst-cache.json` should report 12.
- JSON parsing with `jq empty` should succeed.
- Perf tools pmu-events generation should accept every object without duplicate-alias, unknown-field, or parse errors.
- Schema review should confirm every object has `EventName` and `EventCode`; current optional metadata counts are 10 `UMask`, 0 `RdWrMask`, and 0 `PerPkg`.
- Runtime smoke testing on matching AMD Zen 5 hardware should show representative aliases such as `ic_cache_fill_l2`, `ic_cache_fill_sys`, `ic_fetch_ibs_events.fetch_tagged`, `ic_fetch_ibs_events.sample_discarded`, `ic_fetch_ibs_events.sample_filtered`, `ic_fetch_ibs_events.sample_valid` in `perf list` and resolve them through `perf stat -e <event>`.
