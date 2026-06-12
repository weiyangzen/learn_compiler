# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen6/memory-controller.json

## Purpose

`memory-controller.json` is the AMD Zen 6 perf PMU event table for unified memory controller. It contains 13 raw event aliases covering MEMCLK cycles, activate/precharge/CAS commands, and read/write data-slot clocks.

This file is declarative data rather than executable code. Its role is to let Linux `perf` expose architecture-specific hardware events by stable names instead of making users or metric authors program raw event-code and mask values directly.

## Important APIs/data structures

- Top-level structure: a JSON array of 13 event objects.
- Observed keys: `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `RdWrMask`, `Unit`.
- Public aliases live in `EventName`; representative aliases are `umc_mem_clk`, `umc_act_cmd.all`, `umc_act_cmd.rd`, `umc_act_cmd.wr`, `umc_pchg_cmd.all`, `umc_pchg_cmd.rd`.
- Hardware selectors live in `EventCode`; common code spellings are `0x05` (3), `0x06` (3), `0x0a` (3), `0x14` (3), `0x00` (1).
- PMU unit distribution: `UMCPMC` (13). Missing `Unit` means the normal core PMU path in these files.
- Description coverage is 0 `BriefDescription` entries and 13 `PublicDescription` entries.
- Mask/package metadata coverage is 0 `UMask` entries, 8 `RdWrMask` entries, and 13 `PerPkg` entries.
- Main event-name families include `umc_act_cmd` (3), `umc_pchg_cmd` (3), `umc_cas_cmd` (3), `umc_data_slot_clks` (3), `umc_mem_clk` (1).

## Control flow

The file has no local branches, functions, or runtime loop. Perf supplies the effective flow: the pmu-events generator parses the array, emits compiled event metadata, and the runtime perf command indexes aliases by `EventName`.

When a user selects an alias, perf resolves the entry's `EventCode`, optional `UMask`, optional `RdWrMask`, `Unit`, and package metadata, then programs the matching PMU counter. Metric JSON files can also reference the same aliases inside `MetricExpr` strings, so these event names become dependencies for higher-level formulas.

## Dependencies

- perf `tools/perf/pmu-events` JSON ingestion and generated event-table tooling.
- AMD Zen 6 PMU event encoding for the unified memory controller domain.
- The perf runtime resolver that maps an alias to event code, mask fields, PMU unit, and package scope.
- Read/write command filtering through `RdWrMask`.
- Package-scope aggregation through `PerPkg`.

## Integration points

This file integrates with `tools/perf/pmu-events/arch/x86/amdzen6` as one domain table in the Zen event model. It feeds `perf list`, direct `perf stat -e <event>` collection, and any Zen metric file that names these aliases.

The main integration use case is DRAM command and memory-bandwidth analysis. Unit metadata is the boundary between core and uncore collection paths; entries using `DFPMC`, `L3PMC`, or `UMCPMC` must be routed to those PMU units, while core entries rely on the CPU PMU.

## Risks

- Event names are exact user-facing and metric-facing APIs; a spelling change can break `perf stat -e` usage or derived `MetricExpr` references.
- Aliases that share an event code depend on masks and unit metadata for their meaning, so code-only validation is insufficient.
- `RdWrMask` distinguishes read/write subsets while `EventCode` stays the same; losing the mask changes metric meaning.
- UMC events are package-scoped and may need socket/channel normalization before comparison.

## Test/build signals

- `jq length sources/linux/tools/perf/pmu-events/arch/x86/amdzen6/memory-controller.json` should report 13.
- JSON parsing with `jq empty` should succeed.
- Perf tools pmu-events generation should accept every object without duplicate-alias, unknown-field, or parse errors.
- Schema review should confirm every object has `EventName` and `EventCode`; current optional metadata counts are 0 `UMask`, 8 `RdWrMask`, and 13 `PerPkg`.
- Runtime smoke testing on matching AMD Zen 6 hardware should show representative aliases such as `umc_mem_clk`, `umc_act_cmd.all`, `umc_act_cmd.rd`, `umc_act_cmd.wr`, `umc_pchg_cmd.all`, `umc_pchg_cmd.rd` in `perf list` and resolve them through `perf stat -e <event>`.
