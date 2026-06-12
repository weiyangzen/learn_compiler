# Research: sources/linux/arch/powerpc/perf/power5-pmu.c

## Purpose
This file implements the POWER5 PMU backend. It models POWER5’s direct and event-bus encodings, derives scheduling constraints, computes MMCR settings, supports alternative encodings and marked events, exports generic/cache mappings, and registers the PMU for POWER5 systems.

## Important APIs/data structures
- `unit_cons` and `grsel_shift` describe event-bus unit constraints and storage-subsystem selector placements.
- `power5_get_constraint()` converts a raw event into a constraint tuple covering explicit PMC choice, bus unit/lane selection, GRS subselectors, and the need for a PMC in groups 1-4.
- `event_alternatives`, `find_alternative_bdecode()`, and `power5_get_alternatives()` provide equivalent encodings, including byte-decode variants across PMCs.
- `direct_event_is_marked` and `power5_marked_instr_event()` identify events that require marked instruction sampling.
- `power5_compute_mmcr()` programs MMCR fields for event-bus routing, adders, PMC selects, and sampling state.
- `power5_generic_events`, `power5_cache_events`, and `power5_pmu` define the standard perf mappings and PMU registration object.

## Control flow
- Event setup starts with `power5_get_constraint()`, which validates the PMC field, rejects invalid PMC5/6 uses except for run instructions/cycles, applies unit and byte-lane constraints for bus events, and tracks which PMC group is required.
- `power5_get_alternatives()` expands either static equivalents or byte-decode-derived alternates so the scheduler has more placement options.
- `power5_marked_instr_event()` checks direct-event tables and bus-event properties to decide whether sampling support must be enabled.
- `power5_compute_mmcr()` allocates PMCs, sets TTM, debug, GRS, adder, and PMCSEL fields, and enables sampling when any selected event is marked.
- `init_power5_pmu()` checks `PVR_POWER5` and registers the PMU.

## Dependencies
- Linux perf core, `internal.h`, `asm/reg.h`, and `asm/cputable.h`.
- The common PowerPC `register_power_pmu()` path and `struct mmcr_regs`.

## Integration points
- Registers the architecture PMU named `POWER5`.
- Provides generic and cache event mappings used by perf’s standardized event selectors.
- Relies on PMU flags such as `PPMU_HAS_SSLOT` to describe POWER5-specific behavior to higher-level perf code.

## Risks
- POWER5’s event-bus routing and GRS selector rules are encoded as bit arithmetic, so small mistakes have broad scheduling impact.
- Byte-decode alternatives and marked-event tables are hardware-knowledge-heavy and hard to validate from code structure alone.
- The split between direct events and bus events makes constraint reasoning harder than on later PMUs with more uniform encodings.

## Test/build signals
- Build signals include successful linkage of constraint/MMCR helpers and PMU registration.
- Runtime signals include PMU registration only on POWER5 PVRs, meaningful generic/cache event mappings, and successful scheduling of mixed event sets.
- Failure signals include `-ENODEV` on other CPUs and scheduler rejection for incompatible unit/PMC/bus-lane combinations.
