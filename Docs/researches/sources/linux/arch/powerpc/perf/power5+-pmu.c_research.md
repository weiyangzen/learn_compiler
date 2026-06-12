# Research: sources/linux/arch/powerpc/perf/power5+-pmu.c

## Purpose
This file implements the POWER5+/POWER5++ PMU backend. It is closely related to the POWER5 backend but adds revised alternative encodings, limited-PMC handling, and slightly different event semantics for later POWER5-family processors.

## Important APIs/data structures
- `power5p_get_constraint()` encodes PMC selection and bus-routing constraints, similar to POWER5 but without the explicit PMC group bookkeeping used there.
- `power5p_limited_pmc_event()` marks events pinned to PMC5/6.
- `event_alternatives`, `find_alternative_bdecode()`, and `power5p_get_alternatives()` expose POWER5+-specific equivalent encodings, including extra decode alternatives and add-event substitutes.
- `direct_event_is_marked` and `power5p_marked_instr_event()` identify marked events.
- `power5p_compute_mmcr()` programs MMCR fields for POWER5+.
- `power5p_generic_events`, `power5p_cache_events`, and `power5p_pmu` define the perf-visible mappings and registered PMU object.

## Control flow
- `power5p_get_constraint()` validates PMC selection, rejects most PMC5/6 uses except the cycle/instruction exceptions, enforces unit and byte-lane routing for bus events, and marks the need for a PMC1-4 slot when appropriate.
- `power5p_get_alternatives()` expands static alternatives, byte-decode alternatives, add-event alternatives, and optional RUN-state substitutes while also tracking how many alternatives are limited to PMC5/6.
- `power5p_compute_mmcr()` allocates counters, configures bus routing and selector state, and enables marked sampling where required.
- `init_power5p_pmu()` checks `PVR_POWER5p` and registers the PMU with flags indicating limited PMC5/6 support and sampled-slot behavior.

## Dependencies
- Linux perf core, `internal.h`, `asm/reg.h`, and `asm/cputable.h`.
- PowerPC PMU registration via `register_power_pmu()`.

## Integration points
- Registers the PMU under the name `POWER5+/++`.
- Provides generic/cache mappings and limited-PMC metadata used by the common perf core.
- Shares the broad POWER5 architecture model while specializing for POWER5+ event encodings and alternatives.

## Risks
- The file inherits POWER5’s complexity and adds more alternative-encoding logic, which increases the chance of scheduler inconsistencies.
- Limited-PMC tracking is used inside alternative expansion, so subtle bugs can arise if new alternatives change the PMC5/6 balance.
- Maintenance has to keep the POWER5 and POWER5+ backends behaviorally aligned where intended while preserving real hardware differences.

## Test/build signals
- Build signals include successful static-table compilation and PMU registration linkage.
- Runtime signals include PMU registration on POWER5+ PVRs, working generic/cache events, and broader schedulability from alternative encodings.
- Failure signals include `-ENODEV` on non-POWER5+ CPUs and event-group rejection when routing or limited-PMC constraints cannot be satisfied.
