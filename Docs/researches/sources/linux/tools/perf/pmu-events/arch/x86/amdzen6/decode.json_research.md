# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen6/decode.json

## Purpose

`decode.json` is the AMD Zen 6 perf PMU event table for decode and dispatch frontend. It contains 23 raw event aliases covering op-queue emptiness, decoder versus op-cache dispatch, decoder dispatch classes, and dynamic-token/resource dispatch stalls.

This file is declarative data rather than executable code. Its role is to let Linux `perf` expose architecture-specific hardware events by stable names instead of making users or metric authors program raw event-code and mask values directly.

## Important APIs/data structures

- Top-level structure: a JSON array of 23 event objects.
- Observed keys: `BriefDescription`, `EventCode`, `EventName`, `UMask`.
- Public aliases live in `EventName`; representative aliases are `de_op_queue_empty`, `de_src_op_disp.x86_decoder`, `de_src_op_disp.op_cache`, `de_src_op_disp.all`, `de_dis_ops_from_decoder.any_fp`, `de_dis_ops_from_decoder.any_int`.
- Hardware selectors live in `EventCode`; common code spellings are `0xaf` (8), `0xae` (5), `0xaa` (3), `0x1a0` (3), `0xab` (2), `0xa9` (1), `0x1a2` (1).
- PMU unit distribution: `core` (23). Missing `Unit` means the normal core PMU path in these files.
- Description coverage is 23 `BriefDescription` entries and 0 `PublicDescription` entries.
- Mask/package metadata coverage is 22 `UMask` entries, 0 `RdWrMask` entries, and 0 `PerPkg` entries.
- Main event-name families include `de_dispatch_stall_cycle_dynamic_tokens_part2` (8), `de_dispatch_stall_cycle_dynamic_tokens_part1` (4), `de_src_op_disp` (3), `de_no_dispatch_per_slot` (3), `de_dis_ops_from_decoder` (2), `de_op_queue` (1), `de_disp_stall_cycles_dynamic_tokens_part1` (1), `de_additional_resource_stalls` (1).

## Control flow

The file has no local branches, functions, or runtime loop. Perf supplies the effective flow: the pmu-events generator parses the array, emits compiled event metadata, and the runtime perf command indexes aliases by `EventName`.

When a user selects an alias, perf resolves the entry's `EventCode`, optional `UMask`, optional `RdWrMask`, `Unit`, and package metadata, then programs the matching PMU counter. Metric JSON files can also reference the same aliases inside `MetricExpr` strings, so these event names become dependencies for higher-level formulas.

## Dependencies

- perf `tools/perf/pmu-events` JSON ingestion and generated event-table tooling.
- AMD Zen 6 PMU event encoding for the decode and dispatch frontend domain.
- The perf runtime resolver that maps an alias to event code, mask fields, PMU unit, and package scope.
- Unit-mask handling through `UMask` for subevents and aggregate aliases.

## Integration points

This file integrates with `tools/perf/pmu-events/arch/x86/amdzen6` as one domain table in the Zen event model. It feeds `perf list`, direct `perf stat -e <event>` collection, and any Zen metric file that names these aliases.

The main integration use case is frontend bottleneck and dispatch-source analysis. Unit metadata is the boundary between core and uncore collection paths; entries using `DFPMC`, `L3PMC`, or `UMCPMC` must be routed to those PMU units, while core entries rely on the CPU PMU.

## Risks

- Event names are exact user-facing and metric-facing APIs; a spelling change can break `perf stat -e` usage or derived `MetricExpr` references.
- Aliases that share an event code depend on masks and unit metadata for their meaning, so code-only validation is insufficient.
- Dynamic-token stall events indicate resource pressure rather than instructions retired or dispatched.
- Small naming changes in `.all`, `.op_cache`, or resource suffixes break metric expressions.

## Test/build signals

- `jq length sources/linux/tools/perf/pmu-events/arch/x86/amdzen6/decode.json` should report 23.
- JSON parsing with `jq empty` should succeed.
- Perf tools pmu-events generation should accept every object without duplicate-alias, unknown-field, or parse errors.
- Schema review should confirm every object has `EventName` and `EventCode`; current optional metadata counts are 22 `UMask`, 0 `RdWrMask`, and 0 `PerPkg`.
- Runtime smoke testing on matching AMD Zen 6 hardware should show representative aliases such as `de_op_queue_empty`, `de_src_op_disp.x86_decoder`, `de_src_op_disp.op_cache`, `de_src_op_disp.all`, `de_dis_ops_from_decoder.any_fp`, `de_dis_ops_from_decoder.any_int` in `perf list` and resolve them through `perf stat -e <event>`.
