# Research: sources/linux/arch/powerpc/perf/power7-pmu.c

## Purpose
This file implements the POWER7 PMU backend. It defines POWER7-specific raw event constraints, alternative encodings, marked-instruction detection, MMCR programming, generic/cache event mappings, the named event sysfs catalog, and boot-time PMU registration.

## Important APIs/data structures
- `power7_get_constraint()` encodes PMC affinity and the shared L2 selector constraint used by unit-6 events.
- `event_alternatives` plus `find_alternative_decode()` expose equivalent encodings for dispatch/run-state events and certain decode events.
- `power7_marked_instr_event()` identifies encodings that require `MMCRA_SAMPLE_ENABLE`.
- `power7_compute_mmcr()` assigns PMCs, sets TTM/L2/combine/PMCSEL fields in `MMCR1`, enables sampling in `MMCRA` when needed, and programs privilege filters in `MMCR2`.
- `power7_generic_events`, `power7_cache_events`, and `power7_events_attr` define the generic perf mappings, cache-event mappings, and full named sysfs event catalog.
- `power7_pmu` is the `struct power_pmu` registered for POWER7 and POWER7+ CPUs.

## Control flow
- Event scheduling begins with `power7_get_constraint()`, which validates explicit PMC choices, forbids most PMC5/6 uses except run instructions/cycles, and forces all unit-6 events to agree on `L2SEL`.
- `power7_get_alternatives()` expands static alternatives, decode alternatives, and RUN-only substitutions when requested.
- `power7_compute_mmcr()` first reserves any explicitly requested PMCs, then assigns remaining events to free PMCs 1-4, fills `MMCR1` with unit/combine/l2/pmcsel fields, enables marked sampling in `MMCRA` for marked events, and applies perf privilege exclusions in `MMCR2`.
- `init_power7_pmu()` checks PVR, sets `PPMU_SIAR_VALID` for POWER7+ revisions, and registers the PMU.

## Dependencies
- Linux perf core and the PowerPC PMU registration path.
- Local declarations from `internal.h`, PVR helpers from `asm/cputable.h`, and the event catalog from `power7-events-list.h`.
- PowerPC `struct mmcr_regs` programming conventions and macros from `asm/reg.h`.

## Integration points
- Exposes both generic/cache perf event mappings and a large named `events/` sysfs directory.
- Integrates with the common PowerPC perf core through a populated `struct power_pmu`.
- Uses `PPMU_ALT_SIPR` and optionally `PPMU_SIAR_VALID` flags to describe architectural quirks to the shared higher-level perf logic.

## Risks
- Marked-instruction detection is heavily pattern-based on `psel` and unit fields; missing one encoding would lead to silently incorrect sampling behavior.
- Alternative encodings and decode rewrites complicate scheduling and can hide bugs where one encoding works but an equivalent one does not.
- PMC5/6 restrictions are encoded in several places, so maintenance changes must preserve the run-instruction/run-cycle exception logic consistently.

## Test/build signals
- Build signals include successful preprocessing of `power7-events-list.h` for both event attributes and pointer arrays.
- Runtime signals include PMU registration on POWER7/POWER7+ PVRs, valid sysfs `events/` and `format/` groups, and correct perf generic/cache event translation.
- Failure signals include `-ENODEV` on other CPUs and scheduler rejection when conflicting unit/L2 selector combinations are requested.
