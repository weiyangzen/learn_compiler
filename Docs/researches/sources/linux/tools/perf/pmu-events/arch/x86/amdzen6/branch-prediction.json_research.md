# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen6/branch-prediction.json

## Purpose

`branch-prediction.json` is the AMD Zen 6 perf PMU event table for branch prediction and instruction-side translation. It contains 16 raw event aliases covering branch-prediction redirects plus L1/L2 instruction TLB hits and misses by page size.

This file is declarative data rather than executable code. Its role is to let Linux `perf` expose architecture-specific hardware events by stable names instead of making users or metric authors program raw event-code and mask values directly.

## Important APIs/data structures

- Top-level structure: a JSON array of 16 event objects.
- Observed keys: `BriefDescription`, `EventCode`, `EventName`, `UMask`.
- Public aliases live in `EventName`; representative aliases are `bp_l1_tlb_miss_l2_tlb_hit`, `bp_l1_tlb_miss_l2_tlb_miss.if4k`, `bp_l1_tlb_miss_l2_tlb_miss.if2m`, `bp_l1_tlb_miss_l2_tlb_miss.if1g`, `bp_l1_tlb_miss_l2_tlb_miss.coalesced_4k`, `bp_l1_tlb_miss_l2_tlb_miss.all`.
- Hardware selectors live in `EventCode`; common code spellings are `0x85` (5), `0x94` (4), `0x9f` (3), `0x84` (1), `0x8b` (1), `0x8e` (1), `0x91` (1).
- PMU unit distribution: `core` (16). Missing `Unit` means the normal core PMU path in these files.
- Description coverage is 16 `BriefDescription` entries and 0 `PublicDescription` entries.
- Mask/package metadata coverage is 11 `UMask` entries, 0 `RdWrMask` entries, and 0 `PerPkg` entries.
- Main event-name families include `bp_l1_tlb_miss_l2_tlb_miss` (5), `bp_l1_tlb_fetch_hit` (4), `bp_fe_redir` (3), `bp_l1_tlb` (1), `bp_pipe_correct` (1), `bp_var_target` (1), `bp_early_redir` (1).

## Control flow

The file has no local branches, functions, or runtime loop. Perf supplies the effective flow: the pmu-events generator parses the array, emits compiled event metadata, and the runtime perf command indexes aliases by `EventName`.

When a user selects an alias, perf resolves the entry's `EventCode`, optional `UMask`, optional `RdWrMask`, `Unit`, and package metadata, then programs the matching PMU counter. Metric JSON files can also reference the same aliases inside `MetricExpr` strings, so these event names become dependencies for higher-level formulas.

## Dependencies

- perf `tools/perf/pmu-events` JSON ingestion and generated event-table tooling.
- AMD Zen 6 PMU event encoding for the branch prediction and instruction-side translation domain.
- The perf runtime resolver that maps an alias to event code, mask fields, PMU unit, and package scope.
- Unit-mask handling through `UMask` for subevents and aggregate aliases.

## Integration points

This file integrates with `tools/perf/pmu-events/arch/x86/amdzen6` as one domain table in the Zen event model. It feeds `perf list`, direct `perf stat -e <event>` collection, and any Zen metric file that names these aliases.

The main integration use case is frontend redirection and instruction translation analysis. Unit metadata is the boundary between core and uncore collection paths; entries using `DFPMC`, `L3PMC`, or `UMCPMC` must be routed to those PMU units, while core entries rely on the CPU PMU.

## Risks

- Event names are exact user-facing and metric-facing APIs; a spelling change can break `perf stat -e` usage or derived `MetricExpr` references.
- Aliases that share an event code depend on masks and unit metadata for their meaning, so code-only validation is insufficient.
- Page-size-specific ITLB masks and aggregate masks share codes and can be double counted.
- This file is only in the listed Zen 6 work item; do not infer a matching Zen 5 table from this subset.

## Test/build signals

- `jq length sources/linux/tools/perf/pmu-events/arch/x86/amdzen6/branch-prediction.json` should report 16.
- JSON parsing with `jq empty` should succeed.
- Perf tools pmu-events generation should accept every object without duplicate-alias, unknown-field, or parse errors.
- Schema review should confirm every object has `EventName` and `EventCode`; current optional metadata counts are 11 `UMask`, 0 `RdWrMask`, and 0 `PerPkg`.
- Runtime smoke testing on matching AMD Zen 6 hardware should show representative aliases such as `bp_l1_tlb_miss_l2_tlb_hit`, `bp_l1_tlb_miss_l2_tlb_miss.if4k`, `bp_l1_tlb_miss_l2_tlb_miss.if2m`, `bp_l1_tlb_miss_l2_tlb_miss.if1g`, `bp_l1_tlb_miss_l2_tlb_miss.coalesced_4k`, `bp_l1_tlb_miss_l2_tlb_miss.all` in `perf list` and resolve them through `perf stat -e <event>`.
