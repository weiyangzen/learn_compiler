# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/l3-cache.json

## Purpose

`l3-cache.json` is the AMD Zen 5 perf PMU event table for L3 cache. It contains 17 raw event aliases covering L3 lookup hit/miss state plus sampled cross-interface latency and request buckets.

This file is declarative data rather than executable code. Its role is to let Linux `perf` expose architecture-specific hardware events by stable names instead of making users or metric authors program raw event-code and mask values directly.

## Important APIs/data structures

- Top-level structure: a JSON array of 17 event objects.
- Observed keys: `BriefDescription`, `EnAllCores`, `EnAllSlices`, `EventCode`, `EventName`, `SliceId`, `ThreadMask`, `UMask`, `Unit`.
- Public aliases live in `EventName`; representative aliases are `l3_lookup_state.l3_miss`, `l3_lookup_state.l3_hit`, `l3_lookup_state.all_coherent_accesses_to_l3`, `l3_xi_sampled_latency.dram_near`, `l3_xi_sampled_latency.dram_far`, `l3_xi_sampled_latency.near_cache`.
- Hardware selectors live in `EventCode`; common code spellings are `0xac` (7), `0xad` (7), `0x04` (3).
- PMU unit distribution: `L3PMC` (17). Missing `Unit` means the normal core PMU path in these files.
- Description coverage is 17 `BriefDescription` entries and 0 `PublicDescription` entries.
- Mask/package metadata coverage is 17 `UMask` entries, 0 `RdWrMask` entries, and 0 `PerPkg` entries.
- Main event-name families include `l3_xi_sampled_latency` (7), `l3_xi_sampled_latency_requests` (7), `l3_lookup_state` (3).

## Control flow

The file has no local branches, functions, or runtime loop. Perf supplies the effective flow: the pmu-events generator parses the array, emits compiled event metadata, and the runtime perf command indexes aliases by `EventName`.

When a user selects an alias, perf resolves the entry's `EventCode`, optional `UMask`, optional `RdWrMask`, `Unit`, and package metadata, then programs the matching PMU counter. Metric JSON files can also reference the same aliases inside `MetricExpr` strings, so these event names become dependencies for higher-level formulas.

## Dependencies

- perf `tools/perf/pmu-events` JSON ingestion and generated event-table tooling.
- AMD Zen 5 PMU event encoding for the L3 cache domain.
- The perf runtime resolver that maps an alias to event code, mask fields, PMU unit, and package scope.
- Unit-mask handling through `UMask` for subevents and aggregate aliases.

## Integration points

This file integrates with `tools/perf/pmu-events/arch/x86/amdzen5` as one domain table in the Zen event model. It feeds `perf list`, direct `perf stat -e <event>` collection, and any Zen metric file that names these aliases.

The main integration use case is last-level-cache hit/miss and latency analysis. Unit metadata is the boundary between core and uncore collection paths; entries using `DFPMC`, `L3PMC`, or `UMCPMC` must be routed to those PMU units, while core entries rely on the CPU PMU.

## Risks

- Event names are exact user-facing and metric-facing APIs; a spelling change can break `perf stat -e` usage or derived `MetricExpr` references.
- Aliases that share an event code depend on masks and unit metadata for their meaning, so code-only validation is insufficient.
- The `L3PMC` unit is separate from core PMCs; core-only collection paths will not see these events.
- Sampled latency buckets are not a direct latency histogram for every access.

## Test/build signals

- `jq length sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/l3-cache.json` should report 17.
- JSON parsing with `jq empty` should succeed.
- Perf tools pmu-events generation should accept every object without duplicate-alias, unknown-field, or parse errors.
- Schema review should confirm every object has `EventName` and `EventCode`; current optional metadata counts are 17 `UMask`, 0 `RdWrMask`, and 0 `PerPkg`.
- Runtime smoke testing on matching AMD Zen 5 hardware should show representative aliases such as `l3_lookup_state.l3_miss`, `l3_lookup_state.l3_hit`, `l3_lookup_state.all_coherent_accesses_to_l3`, `l3_xi_sampled_latency.dram_near`, `l3_xi_sampled_latency.dram_far`, `l3_xi_sampled_latency.near_cache` in `perf list` and resolve them through `perf stat -e <event>`.
