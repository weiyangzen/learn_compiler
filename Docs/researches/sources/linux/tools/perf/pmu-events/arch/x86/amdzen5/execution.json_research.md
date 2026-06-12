# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/execution.json

## Purpose

`execution.json` is the AMD Zen 5 perf PMU event table for execution and retirement. It contains 32 raw event aliases covering retired instructions, macro-ops, branches, branch mispredictions, returns, indirect branches, serializing instructions, and retired FP/vector instruction classes.

This file is declarative data rather than executable code. Its role is to let Linux `perf` expose architecture-specific hardware events by stable names instead of making users or metric authors program raw event-code and mask values directly.

## Important APIs/data structures

- Top-level structure: a JSON array of 32 event objects.
- Observed keys: `BriefDescription`, `EventCode`, `EventName`, `UMask`.
- Public aliases live in `EventName`; representative aliases are `ex_ret_instr`, `ex_ret_ops`, `ex_ret_brn`, `ex_ret_brn_misp`, `ex_ret_brn_tkn`, `ex_ret_brn_tkn_misp`.
- Hardware selectors live in `EventCode`; common code spellings are `0xd6` (6), `0xcb` (3), `0x1cf` (3), `0xc0` (1), `0xc1` (1), `0xc2` (1), `0xc3` (1), `0xc4` (1).
- PMU unit distribution: `core` (32). Missing `Unit` means the normal core PMU path in these files.
- Description coverage is 32 `BriefDescription` entries and 0 `PublicDescription` entries.
- Mask/package metadata coverage is 12 `UMask` entries, 0 `RdWrMask` entries, and 0 `PerPkg` entries.
- Main event-name families include `ex_ret_brn` (6), `ex_no_retire` (6), `ex_ret_mmx_fp_instr` (3), `ex_tagged_ibs_ops` (3), `ex_ret_near` (2), `ex_ret_ucode` (2), `ex_ret_uncond` (2), `ex_ret_instr` (1).

## Control flow

The file has no local branches, functions, or runtime loop. Perf supplies the effective flow: the pmu-events generator parses the array, emits compiled event metadata, and the runtime perf command indexes aliases by `EventName`.

When a user selects an alias, perf resolves the entry's `EventCode`, optional `UMask`, optional `RdWrMask`, `Unit`, and package metadata, then programs the matching PMU counter. Metric JSON files can also reference the same aliases inside `MetricExpr` strings, so these event names become dependencies for higher-level formulas.

## Dependencies

- perf `tools/perf/pmu-events` JSON ingestion and generated event-table tooling.
- AMD Zen 5 PMU event encoding for the execution and retirement domain.
- The perf runtime resolver that maps an alias to event code, mask fields, PMU unit, and package scope.
- Unit-mask handling through `UMask` for subevents and aggregate aliases.

## Integration points

This file integrates with `tools/perf/pmu-events/arch/x86/amdzen5` as one domain table in the Zen event model. It feeds `perf list`, direct `perf stat -e <event>` collection, and any Zen metric file that names these aliases.

The main integration use case is non-speculative instruction, branch, and retirement analysis. Unit metadata is the boundary between core and uncore collection paths; entries using `DFPMC`, `L3PMC`, or `UMCPMC` must be routed to those PMU units, while core entries rely on the CPU PMU.

## Risks

- Event names are exact user-facing and metric-facing APIs; a spelling change can break `perf stat -e` usage or derived `MetricExpr` references.
- Aliases that share an event code depend on masks and unit metadata for their meaning, so code-only validation is insufficient.
- Retirement events are non-speculative, so ratios against dispatch events need careful interpretation.
- Branch subtype aliases can be aggregates or subsets depending on mask.

## Test/build signals

- `jq length sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/execution.json` should report 32.
- JSON parsing with `jq empty` should succeed.
- Perf tools pmu-events generation should accept every object without duplicate-alias, unknown-field, or parse errors.
- Schema review should confirm every object has `EventName` and `EventCode`; current optional metadata counts are 12 `UMask`, 0 `RdWrMask`, and 0 `PerPkg`.
- Runtime smoke testing on matching AMD Zen 5 hardware should show representative aliases such as `ex_ret_instr`, `ex_ret_ops`, `ex_ret_brn`, `ex_ret_brn_misp`, `ex_ret_brn_tkn`, `ex_ret_brn_tkn_misp` in `perf list` and resolve them through `perf stat -e <event>`.
