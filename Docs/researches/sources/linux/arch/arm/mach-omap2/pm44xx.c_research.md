# Research: sources/linux/arch/arm/mach-omap2/pm44xx.c

## Purpose
Implements OMAP4+ PM policy and suspend orchestration for OMAP4, OMAP5, and DRA7-class devices, including default powerdomain targets, static wake dependencies, MPUSS integration, and erratum handling.

## Important APIs/Data Structures
- `struct power_state` tracks per-powerdomain suspend and logic-retention targets.
- `struct static_dep_map` describes hardcoded wake dependencies between clockdomains.
- Exported init hooks are `omap4_pm_init_early()` and `omap4_pm_init()`.
- `cpu_suspend_state` records the chosen CPU-domain low-power target.

## Control Flow
- `omap4_pm_init_early()` sets erratum flags based on silicon family/revision.
- `omap4_pm_init()` rejects unsupported OMAP4430 ES1.0, initializes default powerdomain targets via `pwrdm_for_each(pwrdms_setup)`, installs static wake dependencies, initializes MPUSS support, enables clockdomain autoidle, registers suspend hooks, and selects idle initialization.
- During suspend, `omap4_pm_suspend()` saves current targets, programs desired power/logic states, enters low power via `omap4_enter_lowpower()`, then restores target settings and reports mismatches.

## Dependencies
- Depends on powerdomain, clockdomain, MPUSS, SoC-detection, and common PM glue.
- Uses ARM idle hooks and Linux suspend core.

## Integration Points
- Hooks into `pm.c` through `omap_common_suspend_init(omap4_pm_suspend)`.
- Shares PMIC/voltage setup with `omap_twl.c` and `pmic-cpcap.c`, but focuses on powerdomain/clockdomain policy.

## Risks
- Static dependency maps are workarounds for hardware issues; changing them can introduce hangs or timing bugs.
- CPU-domain handling is asymmetric by design, with CPU0/CPU1 managed outside the generic powerdomain loop.
- Bootloader version assumptions are explicit; old firmware can cause PM failures even when kernel code is correct.

## Test/Build Signals
- Build signal is successful compilation for OMAP4+/DRA7 PM configs.
- Runtime signals are successful MPUSS init, working suspend/resume, and absence of powerdomain mismatch logs.
