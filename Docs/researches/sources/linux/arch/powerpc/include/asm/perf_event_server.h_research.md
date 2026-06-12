# Research: sources/linux/arch/powerpc/include/asm/perf_event_server.h

## Purpose
Defines the PMU description interface for classic/server POWER-family processors, including MMCR programming contracts, event-constraint handling, and sysfs event-description helpers.

## Important APIs/data structures
- `struct mmcr_regs` stores the register bundle programmed into the PMU.
- `struct power_pmu` defines naming, counter counts, constraint solvers, alternative selection, memory-source extraction, BHRB hooks, limited-counter handling, flags, and exposed sysfs attributes.
- `PPMU_*` flags describe PMU feature/quirk sets.
- `register_power_pmu()`, `perf_arch_misc_flags()`, `perf_arch_instruction_pointer()`, `read_bhrb()`, and `power_events_sysfs_show()` are key external interfaces.
- `EVENT_ATTR`, `GENERIC_EVENT_ATTR`, `CACHE_EVENT_ATTR`, and `POWER_EVENT_ATTR` generate sysfs metadata entries.

## Control flow
A POWER-family backend registers a populated `power_pmu`, then perf consults its callbacks to compute MMCR settings, choose legal counters, derive alternatives, and publish sysfs event aliases.

## Dependencies
Includes Linux device and type support, IRQ definitions, and UAPI perf-event constants.

## Integration points
Used by PowerPC server/classic PMU drivers and the perf core for POWER processors.

## Risks
Constraint modeling is dense and architecture-specific. Incorrect masks/values in `get_constraint()` or `compute_mmcr()` can make events schedule incorrectly or alias invalid hardware states.

## Test/build signals
Signals include POWER PMU builds, sysfs event exposure, and runtime scheduling of constrained event groups and BHRB-backed sampling.
