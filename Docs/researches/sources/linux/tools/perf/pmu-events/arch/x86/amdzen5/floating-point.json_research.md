# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/floating-point.json

## Purpose

`floating-point.json` is the AMD Zen 5 perf PMU event table for floating-point and vector execution. It contains 135 raw event aliases covering x87, SSE/AVX, scalar/packed, width-specific, pipe-level, bfloat16, and FP store/load operation classes.

This file is declarative data rather than executable code. Its role is to let Linux `perf` expose architecture-specific hardware events by stable names instead of making users or metric authors program raw event-code and mask values directly.

## Important APIs/data structures

- Top-level structure: a JSON array of 135 event objects.
- Observed keys: `BriefDescription`, `EventCode`, `EventName`, `UMask`.
- Public aliases live in `EventName`; representative aliases are `fp_ret_x87_fp_ops.add_sub_ops`, `fp_ret_x87_fp_ops.mul_ops`, `fp_ret_x87_fp_ops.div_sqrt_ops`, `fp_ret_x87_fp_ops.all`, `fp_ret_sse_avx_ops.add_sub_flops`, `fp_ret_sse_avx_ops.mult_flops`.
- Hardware selectors live in `EventCode`; common code spellings are `0x0b` (28), `0x0d` (28), `0x0c` (27), `0x0a` (25), `0x03` (10), `0x08` (7), `0x0e` (6), `0x02` (4).
- PMU unit distribution: `core` (135). Missing `Unit` means the normal core PMU path in these files.
- Description coverage is 135 `BriefDescription` entries and 0 `PublicDescription` entries.
- Mask/package metadata coverage is 135 `UMask` entries, 0 `RdWrMask` entries, and 0 `PerPkg` entries.
- Main event-name families include `sse_avx_ops_retired` (28), `packed_int_op_type` (28), `fp_pack_ops_retired` (27), `fp_ops_retired_by_type` (25), `fp_ret_sse_avx_ops` (10), `fp_ops_retired_by_width` (7), `fp_disp_faults` (6), `fp_ret_x87_fp_ops` (4).

## Control flow

The file has no local branches, functions, or runtime loop. Perf supplies the effective flow: the pmu-events generator parses the array, emits compiled event metadata, and the runtime perf command indexes aliases by `EventName`.

When a user selects an alias, perf resolves the entry's `EventCode`, optional `UMask`, optional `RdWrMask`, `Unit`, and package metadata, then programs the matching PMU counter. Metric JSON files can also reference the same aliases inside `MetricExpr` strings, so these event names become dependencies for higher-level formulas.

## Dependencies

- perf `tools/perf/pmu-events` JSON ingestion and generated event-table tooling.
- AMD Zen 5 PMU event encoding for the floating-point and vector execution domain.
- The perf runtime resolver that maps an alias to event code, mask fields, PMU unit, and package scope.
- Unit-mask handling through `UMask` for subevents and aggregate aliases.

## Integration points

This file integrates with `tools/perf/pmu-events/arch/x86/amdzen5` as one domain table in the Zen event model. It feeds `perf list`, direct `perf stat -e <event>` collection, and any Zen metric file that names these aliases.

The main integration use case is floating-point throughput and instruction-mix analysis. Unit metadata is the boundary between core and uncore collection paths; entries using `DFPMC`, `L3PMC`, or `UMCPMC` must be routed to those PMU units, while core entries rely on the CPU PMU.

## Risks

- Event names are exact user-facing and metric-facing APIs; a spelling change can break `perf stat -e` usage or derived `MetricExpr` references.
- Aliases that share an event code depend on masks and unit metadata for their meaning, so code-only validation is insufficient.
- Many entries differ only by vector width, operation class, or mask; transcription errors can silently move counts between categories.
- Retired operation versus uop wording differs by generation and should not be generalized without source review.

## Test/build signals

- `jq length sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/floating-point.json` should report 135.
- JSON parsing with `jq empty` should succeed.
- Perf tools pmu-events generation should accept every object without duplicate-alias, unknown-field, or parse errors.
- Schema review should confirm every object has `EventName` and `EventCode`; current optional metadata counts are 135 `UMask`, 0 `RdWrMask`, and 0 `PerPkg`.
- Runtime smoke testing on matching AMD Zen 5 hardware should show representative aliases such as `fp_ret_x87_fp_ops.add_sub_ops`, `fp_ret_x87_fp_ops.mul_ops`, `fp_ret_x87_fp_ops.div_sqrt_ops`, `fp_ret_x87_fp_ops.all`, `fp_ret_sse_avx_ops.add_sub_flops`, `fp_ret_sse_avx_ops.mult_flops` in `perf list` and resolve them through `perf stat -e <event>`.
