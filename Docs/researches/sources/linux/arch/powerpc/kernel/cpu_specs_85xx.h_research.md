# Research: sources/linux/arch/powerpc/kernel/cpu_specs_85xx.h

## Purpose
Defines `cpu_specs[]` entries for classic Freescale e500/e500v2 85xx BookE processors, including SPE/EFP user capability exposure and setup hooks.

## Important APIs/data structures
- `static struct cpu_spec cpu_specs[] __initdata`.
- Entries for `e500`, `e500v2`, and a generic fallback.
- Notable fields: `cpu_user_features` exposing SPE/EFP compatibility, `cpu_user_features2 = PPC_FEATURE2_ISEL`, `mmu_features = MMU_FTR_TYPE_FSL_E`, setup hooks `__setup_cpu_e500v1/__setup_cpu_e500v2`, and `cpu_down_flush_e500v2`.

## Control flow
- `identify_cpu()` matches by masked PVR and copies the selected table entry into the active `cpu_spec`.
- Specific e500 and e500v2 entries precede the generic fallback.

## Dependencies
- Requires e500 feature macros, Freescale MMU feature macros, `machine_check_e500`, and the referenced setup/down-flush routines.

## Integration points
- Selected by `cpu_specs.h` when `CONFIG_PPC_85xx` is enabled without `CONFIG_PPC_E500MC`.
- Feeds exception, MMU, and CPU setup logic through `cputable.c`.

## Risks
- User-visible SPE/EFP capability bits must match actual hardware support; over-advertising breaks user ABI assumptions.
- Down-flush and big-physical-address flags affect CPU hotplug and memory management behavior.

## Test/build signals
- Build signal is successful resolution of e500 setup/machine-check symbols.
- Runtime signals include correct aux vector feature advertisement and expected e500/e500v2 MMU behavior.
