# Research: sources/linux/arch/arm/mach-omap2/pm.c

## Purpose
Provides common OMAP2+ PM glue shared across SoC-specific implementations: suspend-ops registration, oscillator-latency storage, clockdomain idle setup, and late PM initialization sequencing.

## Important APIs/Data Structures
- `struct omap2_oscillator` stores startup and shutdown latency metadata.
- `omap_pm_get_oscillator()` exposes those latencies.
- `omap_pm_clkdms_setup()` enables hardware idle on a clockdomain.
- `omap_common_suspend_init()` installs SoC-specific suspend callbacks into generic `platform_suspend_ops`.
- `omap_pm_soc_init` is a function pointer filled by SoC-specific PM code.

## Control Flow
- Under suspend, `omap_pm_enter()` dispatches only `PM_SUSPEND_MEM` to the SoC-specific callback.
- `omap_pm_begin()` enables CPU idle polling and prepares PRCM IRQ handling for OMAP3; `omap_pm_end()` and `omap_pm_wake()` undo that work.
- `omap2_common_pm_late_init()` runs as an OMAP late initcall, initializes PMIC backends (`omap3_twl_init()`, `omap4_twl_init()`, `omap4_cpcap_init()`), finalizes the voltage layer, initializes SmartReflex, invokes `omap_pm_soc_init()`, and then enables autoidle on all clocks.

## Dependencies
- Depends on suspend core, PM OPP support, clock and CPU helpers, OMAP voltage and powerdomain layers, and PRCM helpers.
- Includes `pm.h` for optional backend hooks and `common.h` / `prcm-common.h` for platform integration.

## Integration Points
- Central handoff point between generic Linux suspend infrastructure and SoC-specific OMAP PM implementations like `pm34xx.c`, `pm44xx.c`, or AMx3 PM.
- Coordinates PMIC/voltage initialization before SoC-specific PM setup runs.

## Risks
- Late-init ordering is sensitive: PMIC registration, voltage-layer setup, and SmartReflex init all have to happen before SoC PM starts using them.
- If `omap_pm_soc_init` is absent or fails, the system can boot but with reduced PM functionality.

## Test/Build Signals
- Build signal is successful linkage with optional suspend, PM, and OMAP voltage features.
- Runtime signal is successful PM late-init logging, working suspend entry, and clocks transitioning to autoidle as expected.
