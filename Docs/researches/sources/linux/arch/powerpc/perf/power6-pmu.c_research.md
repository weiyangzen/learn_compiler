# Research: sources/linux/arch/powerpc/perf/power6-pmu.c

## Purpose
This file implements the POWER6 PMU backend. It handles POWER6-specific event encodings, event-bus mux constraints, marked-event detection, MMCR programming, alternative-event expansion, generic/cache mappings, and PMU registration.

## Important APIs/data structures
- `power6_marked_instr_event()` decides whether an event requires marked sampling support based on direct-event tables and event-bus decode state.
- `p6_compute_mmcr()` assigns PMCs and builds `MMCR1`/`MMCRA`, including TTM byte routing, nest subunit muxing, load-lookahead controls, address-select bits, and sampling enablement.
- `p6_get_constraint()` encodes PMC usage, event-bus byte/unit selections, nest subunit constraints, and a count of PMC1-4 users into a compact mask/value pair.
- `event_alternatives` and `p6_get_alternatives()` provide many equivalent encodings plus RUN-only substitutions.
- `power6_generic_events`, `power6_cache_events`, and `power6_pmu` define generic/cache mappings and the registered PMU.

## Control flow
- Constraint calculation in `p6_get_constraint()` validates PMC assignments, rejects most PMC5/6 uses except run cycles/instructions, and records byte-lane unit selections and nest subunit state for event-bus events.
- `p6_compute_mmcr()` first checks for explicit PMC collisions, then assigns unconstrained events to free PMCs 1-4, routes event-bus bytes via TTM selectors, applies nest selector and load-lookahead bits, optionally flips certain bus select values for PMC3/4, and enables marked sampling when required.
- `p6_get_alternatives()` looks up static alternative tables and optionally expands PM_CYC/PM_INST equivalents when counting only RUN state.
- `init_power6_pmu()` checks the PVR and registers the PMU with flags indicating limited PMC5/6 usage and alternate SIPR handling.

## Dependencies
- Linux perf core, PVR detection, and PowerPC PMU registration.
- Local `internal.h`, PowerPC register macros from `asm/reg.h`, and `asm/cputable.h`.
- `struct mmcr_regs` and privilege-control macros such as `MMCR0_PMC1CE`.

## Integration points
- Supplies a full `struct power_pmu` to the common PowerPC perf core.
- Generic/cache event tables allow standard perf events to map onto POWER6-specific encodings.
- Limited PMC handling is exposed through `limited_pmc_event` and PMU flags.

## Risks
- POWER6’s event-bus routing is complex; conflicts in byte-to-unit or nest selector programming can invalidate whole event groups.
- Marked-event detection combines table lookups and dynamic event-bus inspection, which is fragile if undocumented encodings appear.
- The limited PMC5/6 policy is encoded as a special-case exception rather than a more general rule, which can make later maintenance error-prone.

## Test/build signals
- Build signals include successful linkage of the static alternative tables and PMU registration path.
- Runtime signals include correct scheduling of mixed event-bus and direct events, proper generic/cache event translation, and PMU registration only on POWER6 hardware.
- Failure signals include scheduler rejection on mux conflicts and `-ENODEV` on non-POWER6 CPUs.
