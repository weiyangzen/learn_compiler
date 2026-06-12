# Research: sources/linux/arch/arm/mm/proc-arm1020e.S

## Purpose
Provides ARM1020E/1020TE processor MMU and cache support, closely following the ARM1020 implementation but advertising v5TE capabilities and EDSP support.

## Important APIs/Data Structures
- Standard processor hooks `cpu_arm1020e_*` for init, finish, reset, idle, switch, and PTE updates.
- Cache and DMA maintenance routines tailored to the ARM1020E cache geometry.
- `arm1020e_crval` and `__arm1020e_proc_info`.
- `define_processor_functions arm1020e, dabort=v4t_early_abort, pabort=legacy_pabort`.

## Control Flow
- `__arm1020e_setup()` performs cache/TLB invalidation and merges the control-register clear/set masks into the boot-time control word.
- Context switches and PTE updates follow the ARM1020 pattern: flush maintenance, load new TTB, then clean the updated PTE line.
- `cpu_arm1020e_proc_fin()` and `cpu_arm1020e_reset()` disable caches and prepare for restart.

## Dependencies
- Shared macros from `proc-macros.S`.
- Legacy v4/v5 TLB and cache helper tables.
- ARM1020E-specific CPU ID and HWCAP registration in `__arm1020e_proc_info`.

## Integration Points
- Selected when the CPU ID matches `0x4105a200` masked by `0xff0ffff0`.
- Supplies `HWCAP_EDSP` in addition to the baseline ARM1020 capabilities.

## Risks
- Behavior still relies on legacy `armv3_set_pte_ext`, so this support path is tightly bound to old ARM MMU formats.
- Variant mismatches could surface as incorrect control bits or cache handling even if CPU probing partially matches.

## Test/Build Signals
- Build-time signal is successful assembly and registration of the `proc_info` block.
- Runtime signal is correct detection of ARM1020TE-class CPUs and stable MMU/cache operation.
