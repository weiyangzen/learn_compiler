# Research: sources/linux/drivers/usb/dwc3/dwc3-exynos.c

## Purpose
`dwc3-exynos.c` is the Samsung Exynos/Google GS101 DWC3 glue layer. It enables SoC-specific clocks and regulators, creates the DWC3 OF child device, and gates wrapper resources during system sleep.

## Important APIs/Data Structures
`struct dwc3_exynos_driverdata` describes clock names, number of clocks, and an optional suspend-clock index for each compatible. `struct dwc3_exynos` stores the device, clock names/handles, regulator handles for `vdd33` and `vdd10`, and suspend clock metadata. Match data covers Exynos2200, Exynos5250, Exynos5433, Exynos7, Exynos7870, Exynos850, ExynosAutoV920, and Google GS101.

## Control Flow
Probe allocates driver state, retrieves match data, gets all required clocks, enables them in order, optionally enables the suspend clock again for platforms that identify it separately, gets/enables `vdd33` and `vdd10`, and populates child devices from the OF node. On failure it unwinds regulators and clocks. Remove depopulates children, disables clocks, disables the optional suspend clock, and disables regulators.

System suspend disables all configured clocks and regulators. Resume enables regulators first, then clocks in forward order, unwinding clocks if any enable fails. PM uses `DEFINE_SIMPLE_DEV_PM_OPS`, so only system sleep is implemented here; runtime PM is left to children or other framework behavior.

## Dependencies
The file depends on platform, OF match data/population, clocks, and regulator framework APIs. The actual DWC3 core is instantiated by `of_platform_populate()` rather than by direct calls to `dwc3_core_probe()`.

## Integration Points
The driver is a parent wrapper for an OF DWC3 child. Its resource enablement must precede child creation so the core driver can access registers and PHYs. Compatible-specific clock lists encode binding expectations for multiple Exynos generations and GS101. Regulator names `vdd33` and `vdd10` must match the device tree.

## Risks
Clock enable/disable accounting is delicate because `suspend_clk_idx` may refer to a clock already enabled in the main clock loop and then prepared/enabled separately. Resume failure after enabling `vdd33` but failing `vdd10` returns without disabling `vdd33`, which is a potential error-unwind leak. Probe requires an OF node and cannot operate from non-DT platform data. Missing or renamed supplies/clocks fail probe.

## Test/Build Signals
Build with OF, clocks, regulators, and the Exynos DWC3 platform driver. Runtime signals include successful compatible match data selection, all named clocks found and enabled, both regulators enabled, child `dwc3` probe after OF population, and system suspend/resume cycles without clock or regulator imbalance warnings.
