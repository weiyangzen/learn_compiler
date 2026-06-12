# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/data-fabric.json

## Purpose

`data-fabric.json` is the AMD Zen 5 perf PMU event table for Data Fabric. It contains 204 raw event aliases covering socket, DRAM-channel, CFI, cross-socket, DMA, and core-facing data beat traffic.

This file is declarative data rather than executable code. Its role is to let Linux `perf` expose architecture-specific hardware events by stable names instead of making users or metric authors program raw event-code and mask values directly.

## Important APIs/data structures

- Top-level structure: a JSON array of 204 event objects.
- Observed keys: `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, `Unit`.
- Public aliases live in `EventName`; representative aliases are `local_or_remote_socket_read_data_beats_dram_0`, `local_or_remote_socket_read_data_beats_dram_1`, `local_or_remote_socket_read_data_beats_dram_2`, `local_or_remote_socket_read_data_beats_dram_3`, `local_or_remote_socket_read_data_beats_dram_4`, `local_or_remote_socket_read_data_beats_dram_5`.
- Hardware selectors live in `EventCode`; common code spellings are `0x81f` (6), `0x85f` (6), `0x89f` (6), `0x8df` (6), `0x91f` (6), `0x95f` (6), `0x99f` (6), `0x9df` (6).
- PMU unit distribution: `DFPMC` (204). Missing `Unit` means the normal core PMU path in these files.
- Description coverage is 0 `BriefDescription` entries and 204 `PublicDescription` entries.
- Mask/package metadata coverage is 204 `UMask` entries, 0 `RdWrMask` entries, and 204 `PerPkg` entries.
- Main event-name families include `local_or_remote` (72), `local_socket_inbound` (22), `local_socket_outbound` (22), `local_socket_upstream` (16), `remote_socket_upstream` (16), `remote_socket_inbound` (16), `remote_socket_outbound` (16), `local_socket_write` (12).

## Control flow

The file has no local branches, functions, or runtime loop. Perf supplies the effective flow: the pmu-events generator parses the array, emits compiled event metadata, and the runtime perf command indexes aliases by `EventName`.

When a user selects an alias, perf resolves the entry's `EventCode`, optional `UMask`, optional `RdWrMask`, `Unit`, and package metadata, then programs the matching PMU counter. Metric JSON files can also reference the same aliases inside `MetricExpr` strings, so these event names become dependencies for higher-level formulas.

## Dependencies

- perf `tools/perf/pmu-events` JSON ingestion and generated event-table tooling.
- AMD Zen 5 PMU event encoding for the Data Fabric domain.
- The perf runtime resolver that maps an alias to event code, mask fields, PMU unit, and package scope.
- Unit-mask handling through `UMask` for subevents and aggregate aliases.
- Package-scope aggregation through `PerPkg`.

## Integration points

This file integrates with `tools/perf/pmu-events/arch/x86/amdzen5` as one domain table in the Zen event model. It feeds `perf list`, direct `perf stat -e <event>` collection, and any Zen metric file that names these aliases.

The main integration use case is fabric bandwidth and package-level memory traffic analysis. Unit metadata is the boundary between core and uncore collection paths; entries using `DFPMC`, `L3PMC`, or `UMCPMC` must be routed to those PMU units, while core entries rely on the CPU PMU.

## Risks

- Event names are exact user-facing and metric-facing APIs; a spelling change can break `perf stat -e` usage or derived `MetricExpr` references.
- Aliases that share an event code depend on masks and unit metadata for their meaning, so code-only validation is insufficient.
- Numbered channel/link names are easy to desynchronize from event codes or descriptions.
- All entries are `DFPMC` and package scoped, so treating them as per-core events gives misleading aggregation.

## Test/build signals

- `jq length sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/data-fabric.json` should report 204.
- JSON parsing with `jq empty` should succeed.
- Perf tools pmu-events generation should accept every object without duplicate-alias, unknown-field, or parse errors.
- Schema review should confirm every object has `EventName` and `EventCode`; current optional metadata counts are 204 `UMask`, 0 `RdWrMask`, and 204 `PerPkg`.
- Runtime smoke testing on matching AMD Zen 5 hardware should show representative aliases such as `local_or_remote_socket_read_data_beats_dram_0`, `local_or_remote_socket_read_data_beats_dram_1`, `local_or_remote_socket_read_data_beats_dram_2`, `local_or_remote_socket_read_data_beats_dram_3`, `local_or_remote_socket_read_data_beats_dram_4`, `local_or_remote_socket_read_data_beats_dram_5` in `perf list` and resolve them through `perf stat -e <event>`.
