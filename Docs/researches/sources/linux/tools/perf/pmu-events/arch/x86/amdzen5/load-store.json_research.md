# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/load-store.json

## Purpose

`load-store.json` is the AMD Zen 5 perf PMU event table for load/store unit. It contains 87 raw event aliases covering load/store dispatch, store-to-load forwarding conflicts, locks, CLFLUSH/CPUID, SMI/interrupts, tablewalker activity, data-cache/TLB misses, store commit cancels, unaligned accesses, and stall cycles.

This file is declarative data rather than executable code. Its role is to let Linux `perf` expose architecture-specific hardware events by stable names instead of making users or metric authors program raw event-code and mask values directly.

## Important APIs/data structures

- Top-level structure: a JSON array of 87 event objects.
- Observed keys: `BriefDescript6ion`, `BriefDescription`, `EventCode`, `EventName`, `UMask`.
- Public aliases live in `EventName`; representative aliases are `ls_bad_status2.stli_other`, `ls_locks.bus_lock`, `ls_ret_cl_flush`, `ls_ret_cpuid`, `ls_dispatch.ld_dispatch`, `ls_dispatch.store_dispatch`.
- Hardware selectors live in `EventCode`; common code spellings are `0x43` (12), `0x44` (12), `0x59` (12), `0x5a` (12), `0x45` (10), `0x29` (4), `0x4b` (4), `0x41` (3).
- PMU unit distribution: `core` (87). Missing `Unit` means the normal core PMU path in these files.
- Description coverage is 86 `BriefDescription` entries and 0 `PublicDescription` entries.
- Mask/package metadata coverage is 80 `UMask` entries, 0 `RdWrMask` entries, and 0 `PerPkg` entries.
- Main event-name families include `ls_dmnd_fills_from_sys` (12), `ls_any_fills_from_sys` (12), `ls_sw_pf_dc_fills` (12), `ls_hw_pf_dc_fills` (12), `ls_l1_d_tlb_miss` (10), `ls_dispatch` (4), `ls_pref_instr_disp` (4), `ls_mab_alloc` (3).

## Control flow

The file has no local branches, functions, or runtime loop. Perf supplies the effective flow: the pmu-events generator parses the array, emits compiled event metadata, and the runtime perf command indexes aliases by `EventName`.

When a user selects an alias, perf resolves the entry's `EventCode`, optional `UMask`, optional `RdWrMask`, `Unit`, and package metadata, then programs the matching PMU counter. Metric JSON files can also reference the same aliases inside `MetricExpr` strings, so these event names become dependencies for higher-level formulas.

## Dependencies

- perf `tools/perf/pmu-events` JSON ingestion and generated event-table tooling.
- AMD Zen 5 PMU event encoding for the load/store unit domain.
- The perf runtime resolver that maps an alias to event code, mask fields, PMU unit, and package scope.
- Unit-mask handling through `UMask` for subevents and aggregate aliases.

## Integration points

This file integrates with `tools/perf/pmu-events/arch/x86/amdzen5` as one domain table in the Zen event model. It feeds `perf list`, direct `perf stat -e <event>` collection, and any Zen metric file that names these aliases.

The main integration use case is memory-ordering, data-cache, and load/store bottleneck analysis. Unit metadata is the boundary between core and uncore collection paths; entries using `DFPMC`, `L3PMC`, or `UMCPMC` must be routed to those PMU units, while core entries rely on the CPU PMU.

## Risks

- Event names are exact user-facing and metric-facing APIs; a spelling change can break `perf stat -e` usage or derived `MetricExpr` references.
- Aliases that share an event code depend on masks and unit metadata for their meaning, so code-only validation is insufficient.
- Several events count stalls, conflicts, or cancellations rather than completed accesses.
- Many aliases share event codes and differ only by masks, making mask review as important as name review.

## Test/build signals

- `jq length sources/linux/tools/perf/pmu-events/arch/x86/amdzen5/load-store.json` should report 87.
- JSON parsing with `jq empty` should succeed.
- Perf tools pmu-events generation should accept every object without duplicate-alias, unknown-field, or parse errors.
- Schema review should confirm every object has `EventName` and `EventCode`; current optional metadata counts are 80 `UMask`, 0 `RdWrMask`, and 0 `PerPkg`.
- Runtime smoke testing on matching AMD Zen 5 hardware should show representative aliases such as `ls_bad_status2.stli_other`, `ls_locks.bus_lock`, `ls_ret_cl_flush`, `ls_ret_cpuid`, `ls_dispatch.ld_dispatch`, `ls_dispatch.store_dispatch` in `perf list` and resolve them through `perf stat -e <event>`.
