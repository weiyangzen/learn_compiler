# Research: sources/linux/arch/arm/mach-omap2/prm2xxx.c

## Purpose
This file implements the OMAP2-specific PRM backend: reset-source decoding, system reset through DPLL reset, module wake-status clearing, OMAP2 powerdomain operations, and simple clockdomain sleep/wakeup forcing.

## Important APIs/data structures
- `omap2xxx_prm_reset_src_map[]` maps OMAP2 wakeup reset bits to the standardized reset-source IDs.
- `omap2_pwrdm_operations` exposes OMAP2 powerdomain callbacks such as `pwrdm_set_next_pwrst`, `pwrdm_read_pwrst`, and memory/logic helpers shared from `prm2xxx_3xxx.c`.
- `omap2xxx_prm_ll_data` registers OMAP2-specific low-level PRM callbacks with the common layer.
- Exported helpers: `omap2xxx_clkdm_sleep()` and `omap2xxx_clkdm_wakeup()` manipulate FORCESTATE.

## Control flow
Boot init calls `omap2xxx_prm_init()`, which registers `omap2xxx_prm_ll_data` with the generic PRM layer. At runtime, generic PRM wrappers delegate reset-source reads, hard-reset handling, and restart requests into this file. Powerdomain and clockdomain code invoke the exported OMAP2 ops to program PM_PWSTCTRL and FORCESTATE bits.

## Dependencies
- Depends on `powerdomain.h`, `clockdomain.h`, `prm2xxx.h`, `cm2xxx_3xxx.h`, and `prm-regbits-24xx.h`.
- Uses `omap2_prm_*` register helpers from `prm2xxx_3xxx.h` and reset helpers from `prm2xxx_3xxx.c`.

## Integration points
- `prm_common.c` consumes `omap2xxx_prm_ll_data` through `prm_register()`.
- Clockdomain code can call `omap2xxx_clkdm_sleep()` / `wakeup()` to force the associated powerdomain state.
- Powerdomain tables bind `omap2_pwrdm_operations` for OMAP2 hardware.

## Risks
- OMAP24xx power-state encoding is inverted relative to later SoCs; translation mistakes would misreport ON/RET/OFF.
- Reset relies on DPLL reset side effects and an OCP barrier readback.
- `omap2xxx_prm_clear_mod_irqs()` assumes the wake-status bits may be written back directly to clear them.

## Test/build signals
- Compile-time signal through registration with `prm_common.c` and powerdomain ops linkage.
- Runtime signal through working restart, wake-status clearing, and correct OMAP2 power-state reads/writes.
