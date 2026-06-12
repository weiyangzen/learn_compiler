# Research: sources/linux/arch/arm/mach-omap2/common.h

## Purpose
`common.h` is the broad shared declarations header for OMAP2+ machine support. It exposes init hooks, PM helpers, restart handlers, low-level SMP or GIC helpers, DMA platform data, reserve hooks, and assorted SoC-specific entry points used throughout `mach-omap2`.

## Important APIs/Data Structures
Important declarations include PM init hooks such as `omap3_pm_init()`, `omap4_pm_init()`, and `amx3_common_pm_init()`, SoC lifecycle hooks like `omap3430_init_early()` or `dra7xx_init_late()`, restart functions for multiple SoC families, and low-level SMP helpers such as `omap4_enter_lowpower()`. The macro `omap_test_timeout()` is a widely used polling helper that loops with `udelay(1)` until a condition succeeds or a timeout expires. The header also exports `dma_plat_info`, `omap_dss_reset()`, and the `omap_pm_soc_init` function pointer.

## Control Flow
The header itself has no implementation, but it defines the interface shape of much of the machine layer. Conditional compilation gates many declarations so the same header can serve OMAP2 through DRA7 and AM43xx configurations without forcing dead code into every build.

## Dependencies
It includes Linux IRQ, delay, I2C, TWL, reboot, and OMAP interrupt-controller headers plus ARM cache and processor helpers. It also includes the local `i2c.h`, showing that some shared machine code depends on custom peripheral reset helpers.

## Integration Points
Most files in this subset include `common.h` directly or indirectly. Power-management files use the timeout macro and PM declarations, device integration files use `dma_plat_info` and reset helpers, and SoC init code relies on the many early or late init prototypes declared here.

## Risks
Because the header is wide in scope, interface drift is the main risk. Conditional stubs can hide missing implementations until a config changes. The timeout macro is also a behavioral contract used by many reset or polling routines, so changes there would affect a large fraction of the machine layer.

## Test/Build Signals
The build signal is broad successful compilation across multiple SoC and config combinations. Runtime confidence comes from correct early init, PM, restart, and low-level helper behavior in the files that include this header.
