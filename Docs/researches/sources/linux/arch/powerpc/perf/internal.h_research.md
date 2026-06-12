# Research: sources/linux/arch/powerpc/perf/internal.h

## Purpose
This header centralizes forward declarations for architecture-specific PMU initialization entry points used inside the PowerPC perf subsystem. It is a thin coordination header rather than a behavioral component.

## Important APIs/data structures
- Declares `init_ppc970_pmu()`, `init_power5_pmu()`, `init_power5p_pmu()`, `init_power6_pmu()`, `init_power7_pmu()`, `init_power8_pmu()`, `init_power9_pmu()`, `init_power10_pmu()`, `init_power11_pmu()`, and `init_generic_compat_pmu()`.
- All declarations are marked `__init`, indicating they are boot-time PMU registration hooks.

## Control flow
- No local control flow exists here. Control flow is external: platform selection code can include this header and call the appropriate initializer based on CPU/PVR detection.

## Dependencies
- Relies on the kernel’s `__init` annotation being in scope from includers.
- Included by multiple PMU implementation files such as `isa207-common.h`, `power5-pmu.c`, `power5+-pmu.c`, `power6-pmu.c`, and `power7-pmu.c`.

## Integration points
- Serves as the shared declaration layer tying together the per-generation PMU implementation files in this directory subset.
- Enables later-generation common code such as `isa207-common.h` to reference PMU init symbols without circular includes.

## Risks
- Because it is only declarations, drift between prototypes here and definitions elsewhere would be a compile-time failure.
- It provides no documentation on call order or mutual exclusivity, so callers must already know the CPU-detection strategy.

## Test/build signals
- Primary build signal is successful linking against the matching PMU implementation objects.
- There are no runtime signals from this header itself; runtime validation depends on the callers invoking the correct init routine for the active processor generation.
