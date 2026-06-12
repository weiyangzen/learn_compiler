# Research: sources/linux/arch/arm/mach-omap2/omap_phy_internal.c

## Purpose
Performs one early boot workaround for OMAP4430 by powering down the internal USB PHY so the SoC can enter retention states correctly until the USB stack explicitly enables the PHY.

## Important APIs/Data Structures
- `omap4430_phy_power_down()` is the only function.
- Uses SCM base constants and writes `PHY_PD` into `CONTROL_DEV_CONF`.

## Control Flow
- The function exits immediately unless `cpu_is_omap44xx()` is true.
- It maps a small control-module window with `ioremap()`, writes the PHY power-down bit, then unmaps.
- Registration uses `omap_early_initcall()`, so the workaround runs before normal driver initialization.

## Dependencies
- Depends on OMAP control-module address definitions from `control.h` and SoC identification from `soc.h`.
- Uses low-level MMIO helpers and early-init infrastructure.

## Integration Points
- Complements later USB/MUSB driver bring-up by leaving the PHY disabled until the driver needs it.
- Supports PM behavior rather than generic USB functionality.

## Risks
- Early MMIO mapping failure leaves the PHY enabled and may block core retention.
- The code is intentionally blunt: an incorrect address or bit definition would affect a global power-control register during early boot.

## Test/Build Signals
- Build signal is simple compilation for OMAP4-capable ARM kernels.
- Runtime signal is absence of the init error log and correct suspend/retention behavior on OMAP4430 with internal PHY hardware.
