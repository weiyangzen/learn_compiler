# Research: sources/linux/arch/powerpc/perf/power8-pmu.c

## Purpose
Implements the POWER8 PMU description used by the PowerPC perf core. It exposes generic and cache events, maps branch-history filtering, and registers the `power_pmu` backend when the CPU PVR matches POWER8 variants.

## Important APIs/Data Structures
- `struct power_pmu power8_pmu`: central capability table consumed by `register_power_pmu()`.
- `event_alternatives[][MAX_ALT]`: maps raw events to equivalent encodings.
- `power8_cache_events[][][]`: perf cache-event translation table.
- `power8_bhrb_filter_map()` and `power8_config_bhrb()`: BHRB filter validation and MMCRA programming.
- External ISA helpers from `isa207-common.h`: `isa207_compute_mmcr()`, `isa207_get_constraint()`, `isa207_disable_pmc()`, memory sampling helpers.

## Control Flow
- Enumerates raw events from `power8-events-list.h`.
- Builds sysfs-visible generic/cache event attributes and attribute groups.
- Uses `power8_get_alternatives()` to delegate alternative-event lookup to ISA 2.07 helper logic.
- Converts branch sampling requests into POWER8 IFM bits; unsupported branch modes return `-1`.
- Registers the PMU in `init_power8_pmu()` only for POWER8/POWER8E/POWER8NVL, then advertises EBB support to userspace.

## Dependencies
- `isa207-common.h` for MMCR programming and constraint logic.
- Perf core types/macros such as `GENERIC_EVENT_ATTR`, `CACHE_EVENT_ATTR`, `register_power_pmu()`.
- CPU feature state via `cur_cpu_spec`, `cpu_has_feature()`, `mfspr()`.

## Integration Points
- Hooks into the architecture perf initialization path through `init_power8_pmu()`.
- Exposes event and format sysfs groups consumed by `perf list`.
- Shares ISA 2.07 generic logic with other POWER8/POWER9 PMU implementations.

## Risks
- Unsupported BHRB filter combinations fail with `-1`; user-visible behavior depends on perf validating that result cleanly.
- Event alternatives and cache mappings are table-driven; stale tables would silently skew counts.
- PMAO workaround visibility depends on runtime CPU feature detection.

## Test/Build Signals
- Build-time signal is successful compilation against `isa207-common.h` and perf macros.
- Runtime signals include successful `register_power_pmu()`, `perf list` showing POWER8 events, and EBB capability appearing in userspace-visible CPU features.
