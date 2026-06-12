# Research: sources/linux/arch/powerpc/perf/power10-pmu.c

## Purpose
This file implements the POWER10 PMU backend, plus a mostly cloned POWER11 backend, on top of the shared ISA 2.07+ infrastructure. It defines POWER10-specific raw event format fields, event aliases, cache tables, BHRB filter behavior, DD1-vs-later event differences, and PMU registration logic.

## Important APIs/data structures
- `power10_event_alternatives` provides the POWER10-specific alternative encodings for cycles and instructions.
- `power10_check_attr_config()` extends shared validation with a POWER10-specific rejection of sample-mode value `0x10`.
- `power10_events_attr_dd1` and `power10_events_attr` define the exported event sysfs catalogs for DD1 silicon versus later revisions.
- `power10_pmu_format_group` exposes a wide raw ABI including `event`, `combine`, `sdar_mode`, `radix_scope`, `src_sel`, `src_mask`, `src_match`, and Power10’s `config1:thresh_cmp`.
- `power10_cache_events_dd1` and `power10_cache_events` define generalized cache-event mappings for perf cache events.
- `power10_pmu` is the registered `struct power_pmu`, delegating core scheduling/programming to `isa207-common.c` while adding POWER10-specific attr groups, BHRB handling, capabilities, and event tables.

## Control flow
- `init_power10_pmu()` checks `PVR_POWER10`, sets the PMU flags for DD1 hardware when needed, enables extended perf register support via `PERF_REG_EXTENDED_MASK = PERF_REG_PMU_MASK_31`, selects DD1-specific generic events/attr groups/cache tables if applicable, registers the PMU, and advertises EBB support to userspace.
- `init_power11_pmu()` checks `PVR_POWER11`, copies `power10_pmu` into `power11_pmu`, renames it, sets the same extended-register mask, registers it, and also enables EBB exposure.
- Event scheduling uses the shared `isa207_get_constraint()` and `isa207_compute_mmcr()` logic, but `power10_compute_mmcr()` exists as a thin wrapper that passes `power10_pmu.flags` into the shared code path.
- BHRB sampling requests flow through `power10_bhrb_filter_map()`, which translates a subset of branch sample flags into MMCRA IFM filter bits and rejects unsupported branch filter combinations.
- If BHRB is enabled, `power10_config_bhrb()` applies the selected IFM bits to `MMCRA`.

## Dependencies
- Includes `isa207-common.h` and reuses most of its exported helpers.
- Depends on PowerCPU PVR detection, `cur_cpu_spec`, and PMU registration through `register_power_pmu()`.
- Uses the event catalog from `power10-events-list.h`.
- Interacts with the perf register-sampling path by setting `PERF_REG_EXTENDED_MASK` declared in `perf_regs.c`.

## Integration points
- Registers the architecture PMU named `POWER10` or `Power11` through the common PowerPC `register_power_pmu()` path.
- Supplies `attr_groups`, generic events, cache events, and `check_attr_config` used by the generic PowerPC perf core.
- Integrates with branch-history recording through `config_bhrb` and `bhrb_filter_map`.
- Enables perf extended PMU register sampling for ISA 3.1 systems by advertising `PERF_PMU_CAP_EXTENDED_REGS` and the extended register mask.

## Risks
- DD1-specific event tables mean silicon revision detection must stay exact; a wrong PVR config would expose the wrong generic and cache mappings.
- The file relies on shared helpers for most hard logic, so mismatches between POWER10’s wider raw format and the shared code are subtle and can be hard to localize.
- The PMU exposes a large raw format surface, including `config1`; userspace errors are common and validation has to remain tight to avoid bad MMCR programming.

## Test/build signals
- Build signals include successful inclusion of `power10-events-list.h`, linkage against shared ISA 2.07 helpers, and availability of `PERF_REG_PMU_MASK_31`.
- Runtime signals include PMU registration on POWER10/11 PVRs, correct DD1-vs-later event lists in sysfs, BHRB filtering for supported branch sample modes, and EBB support reflected in `cpu_user_features2`.
- Failure signals include `-ENODEV` on non-POWER10/11 processors and `-EINVAL` from `power10_check_attr_config()` for unsupported sample encodings.
