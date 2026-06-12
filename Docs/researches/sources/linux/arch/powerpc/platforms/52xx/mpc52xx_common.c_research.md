# Research: sources/linux/arch/powerpc/platforms/52xx/mpc52xx_common.c

## Purpose
This file contains common MPC52xx utility code for device mapping, XLB arbiter setup, PSC clock-divider programming, watchdog-based restart, and AC97 reset via GPIO.

## Important APIs/Data Structures
Global mappings include `mpc52xx_wdt`, `mpc52xx_cdm`, `simple_gpio`, and `wkup_gpio`. Exported/public APIs are `mpc5200_setup_xlb_arbiter()`, `mpc52xx_declare_of_platform_devices()`, `mpc52xx_map_common_devices()`, `mpc52xx_set_psc_clkdiv()`, `mpc52xx_restart()`, and `mpc5200_psc_ac97_gpio_reset()`.

## Control Flow
Boot-time callers first map key GPT/CDM/GPIO blocks in `mpc52xx_map_common_devices()`. `mpc5200_setup_xlb_arbiter()` maps the XLB and programs priorities plus an erratum workaround. Later callers may set PSC clock divisors through the mapped CDM block, request watchdog-based restart, or use GPIO remuxing to cold-reset AC97 on PSC1/PSC2.

## Dependencies
Depends on OF matching, I/O mapping, PowerPC SPR access for silicon revision, and MPC52xx register definitions.

## Integration Points
This is the shared layer used by every 52xx board file in the subset and by PM/restart/audio support code. Several functions are exported for use by other drivers.

## Risks
Persistent mappings are required because restart may run in interrupt context. The watchdog mapping only appears if a GPT node advertises `has-wdt`; otherwise restart degrades to an unrecoverable halt. AC97 reset relies on precise pinmux toggling and timing delays.

## Test/Build Signals
Build signals are exported symbols and successful common object linkage. Runtime signals include XLB mapping errors, restart watchdog availability, and AC97 reset diagnostics on invalid PSC selection.
