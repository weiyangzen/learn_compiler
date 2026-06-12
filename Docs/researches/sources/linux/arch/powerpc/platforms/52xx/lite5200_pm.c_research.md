# Research: sources/linux/arch/powerpc/platforms/52xx/lite5200_pm.c

## Purpose
This file implements Lite5200-specific suspend handling, especially `PM_SUSPEND_MEM`, which is deeper than the generic MPC52xx standby path and requires board-specific save/restore around low-power entry code in SRAM.

## Important APIs/Data Structures
Global pointers cache mapped IMMR sub-blocks (`cdm`, `pic`, `bes`, `xlb`, `gps`, `gpw`, `pci`, `sram`, `mbar`). Saved copies of those register blocks are kept in static structs and arrays. The entry point is `lite5200_pm_init()` registering `lite5200_pm_ops`.

## Control Flow
`lite5200_pm_begin()` records the requested target state. `lite5200_pm_prepare()` either delegates standby handling to generic MPC52xx PM or maps the IMMR and subregions for suspend-to-RAM. `lite5200_pm_enter()` delegates standby to generic PM, or for suspend-to-RAM saves register state, enables kernel FP state, calls `lite5200_low_power()` from assembly, restores all saved blocks, and unmaps the IMMR window. Finish/end handle generic PM completion and reset the target state.

## Dependencies
Depends on OF resource lookup, `asm/mpc52xx.h` register layouts, the assembly routine in `lite5200_sleep.S`, and generic MPC52xx PM helpers for standby.

## Integration Points
Installed by `lite5200.c` only on Lite5200 builds. It coexists with generic MPC52xx PM by delegating `PM_SUSPEND_STANDBY` to the shared implementation.

## Risks
This path manually saves and restores a large amount of SoC state and assumes fixed IMMR offsets and a 16 KiB SRAM region. Any missed register, mapping failure, or mismatch with assembly resume expectations can break wakeup.

## Test/Build Signals
Build signals include registration of `platform_suspend_ops` and linkage to `lite5200_low_power`. Runtime signals are successful state validation, mapping of IMMR resources, and functional resume from `PM_SUSPEND_MEM`.
