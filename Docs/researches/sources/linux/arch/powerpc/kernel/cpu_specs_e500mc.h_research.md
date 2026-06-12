# Research: sources/linux/arch/powerpc/kernel/cpu_specs_e500mc.h

## Purpose
Provides CPU specification entries for Freescale e500mc, e5500, and e6500 processors, including 32-bit and 64-bit BookE capability distinctions.

## Important APIs/data structures
- `static struct cpu_spec cpu_specs[] __initdata`.
- `COMMON_USER_BOOKE` changes depending on `CONFIG_PPC64`.
- Entries define `cpu_setup`, optional `cpu_restore`, `cpu_down_flush`, PMU counts, MMU capabilities like `MMU_FTR_USE_TLBILX`, and altivec exposure for e6500.

## Control flow
- `identify_cpu()` matches the PVR and selects the corresponding e500mc/e5500/e6500 entry.
- The e500mc entry exists only on `CONFIG_PPC32`; e5500/e6500 are present across relevant builds.

## Dependencies
- Depends on e500mc/e55xx/e65xx feature macros, `machine_check_e500mc`, and setup/restore/down-flush routines.

## Integration points
- Selected by `cpu_specs.h` when `CONFIG_PPC_E500MC` is enabled.
- Supplies the low-level CPU description used by bringup, hotplug, PMU code, and MMU handling.

## Risks
- The mixed 32-bit/64-bit conditional structure means config mistakes can silently omit valid entries.
- e6500 advertises AltiVec compatibility; wrong feature exposure would break user-space assumptions and kernel save/restore behavior.

## Test/build signals
- Build signal is successful resolution of `__setup_cpu_e500mc/e5500/e6500` and optional restore hooks.
- Runtime signals include correct PMU count, TLBILX behavior, and feature advertisement on e500mc-derived systems.
