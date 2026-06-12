# Research: sources/linux/arch/arm/mach-omap2/omap2-restart.c

## Purpose
Implements OMAP2xxx restart handling, including the clock lookups needed to force the DPLL into bypass-friendly state before asserting a system reset.

## Important APIs/Data Structures
- `void omap2xxx_restart(enum reboot_mode mode, const char *cmd)`
- `static int __init omap2xxx_common_look_up_clks_for_reset(void)`
- State: `reset_virt_prcm_set_ck`, `reset_sys_ck`

## Control Flow
At postcore init, `omap2xxx_common_look_up_clks_for_reset()` resolves the `virt_prcm_set` and `sys_ck` clocks and caches them. During reboot, `omap2xxx_restart()` reads the current system-clock rate, programs the virtual PRCM-set clock to the same rate so the DPLL enters bypass-compatible configuration, then calls `omap_prm_reset_system()` to trigger reset.

## Dependencies
- Linux clock framework.
- OMAP PRM reset routine from `prm.h`.
- SoC-common initcall macros from `common.h`.

## Integration Points
- Selected as the restart callback by broader OMAP machine setup code outside this file.
- Complements the simpler OMAP3/4 restart implementations for other families.

## Risks
- If either cached clock lookup fails, reboot support degrades before user-visible restart attempts.
- The restart path ignores `cmd`, so reboot-mode persistence is not implemented despite the comment.

## Test/Build Signals
- `omap_postcore_initcall()` is the main build/runtime registration signal.
- Error handling is minimal; practical validation is whether OMAP2 boards reboot reliably.
