# Research: sources/linux/arch/arm/mach-omap2/pm34xx.c

## Purpose
Implements OMAP3 power management, including idle entry, suspend sequencing, PRCM wake IRQ handling, SRAM-assisted low-power transitions, erratum workarounds, and per-powerdomain suspend-target management.

## Important APIs/Data Structures
- `struct power_state` stores each managed powerdomain and its target/saved suspend states.
- Key exported entry points: `omap3_pm_off_mode_enable()`, `omap3_pm_get_suspend_state()`, `omap3_pm_set_suspend_state()`, `omap_push_sram_idle()`, and `omap3_pm_init()`.
- `omap_sram_idle()` is the core low-power transition routine used by both idle and suspend paths.

## Control Flow
- `omap3_pm_init()` configures errata, PRCM registers, wakeup IRQ handlers, PMIC-derived off-mode policy, all powerdomains, clockdomain idle, and SRAM/secure-context support.
- `omap3_pm_suspend()` snapshots target states, programs each powerdomain, suspends the interrupt controller, enters `omap_sram_idle(false)`, then restores and reports actual results.
- `omap_sram_idle()` computes save requirements from the MPU target state, coordinates NEON/PER/CORE handling, saves context as needed, executes suspend/WFI from SRAM, then restores contexts and post-transition bookkeeping.
- IRQ handlers clear PRCM wake and IO status bits separately to avoid losing mux-related IO wake sources.

## Dependencies
- Depends on powerdomain and clockdomain frameworks, PRCM/CM/PRM helpers, SDRC, SRAM helpers, secure services, cpuidle, and interrupt-controller save/restore support.

## Integration Points
- Registered into common suspend glue through `omap_common_suspend_init(omap3_pm_suspend)`.
- Uses `pm.c`, `powerdomain.c`, `omap_twl.c`, and various PRCM helpers as supporting layers.
- Exposes knobs used by `pm-debug.c`.

## Risks
- The file is dense with errata-specific behavior, conditional secure-device handling, and SRAM-executed paths; small changes can destabilize suspend or resume.
- Many failures appear only on particular silicon revisions or device types (`GP`, `EMU`, `SEC`, `HS`).
- The secure RAM save path intentionally hard-loops on fatal failure, so misbehavior is severe.

## Test/Build Signals
- Build signal is successful compilation for `CONFIG_ARCH_OMAP3`.
- Runtime signals are successful IRQ registration, stable idle, accurate powerdomain transitions, and functional suspend/resume across supported OMAP3 revisions.
