# Research: sources/linux/arch/powerpc/perf/power9-pmu.c

## Purpose
Implements the POWER9 PMU backend for perf, including raw event format exposure, generic/cache event tables, blacklist handling for specific DD levels, and POWER9-specific attribute validation.

## Important APIs/Data Structures
- `struct power_pmu power9_pmu`: registration object passed to `register_power_pmu()`.
- `p9_dd21_bl_ev[]` and `p9_dd22_bl_ev[]`: revision-specific event blacklists.
- `power9_event_alternatives[][]`: alternate encodings.
- `power9_cache_events[][][]`: generalized cache-event map.
- `power9_check_attr_config()`: rejects invalid sample-mode combinations before scheduling.

## Control Flow
- Builds the POWER9 event enum by including `power9-events-list.h`.
- Publishes sysfs `events`, `format`, and `caps` groups, including explicit raw-field format attributes absent from the shared ISA 2.07 format group.
- `power9_get_alternatives()` delegates to `isa207_get_alternatives()`.
- `power9_bhrb_filter_map()` validates supported branch-stack filters and `power9_config_bhrb()` programs MMCRA.
- `init_power9_pmu()` checks the PVR, installs revision-specific blacklists for non-Cumulus parts, sets `PERF_REG_EXTENDED_MASK`, registers the PMU, and advertises EBB.

## Dependencies
- Shared ISA 2.07 logic in `isa207-common.h`.
- Perf extended register support via `PERF_PMU_CAP_EXTENDED_REGS`.
- PVR helpers/macros for revision detection.

## Integration Points
- Used by architecture perf bring-up for POWER9 CPUs.
- Supplies perf sysfs metadata consumed by `perf list` and raw-event syntax parsers.
- Memory data-source and weight handling are delegated to common ISA 2.07 helpers.

## Risks
- Revision blacklist logic is table-driven and depends on exact PVR decoding.
- Invalid raw sample fields are rejected only through `power9_check_attr_config()`; missing cases could permit unusable events.
- Config-space comments and bitfield exposure must remain aligned with hardware definitions.

## Test/Build Signals
- Build signal is correct linkage against ISA 2.07 perf helpers and `PERF_REG_PMU_MASK_300`.
- Runtime signals include PMU registration on POWER9 only, expected blacklist filtering by revision, and `perf record/report` support for extended PMU registers.
