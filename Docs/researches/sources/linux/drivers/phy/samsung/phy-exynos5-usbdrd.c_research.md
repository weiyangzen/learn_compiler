# Research: sources/linux/drivers/phy/samsung/phy-exynos5-usbdrd.c

## Purpose
This file implements Samsung Exynos USB DRD PHY support for a broad SoC range, including Exynos5, Exynos7, Exynos7870/850/990/2200, ExynosAuto v920, and GS101. It manages UTMI USB2, PIPE3/USB3, combo USB31, PMA/PCS tuning, regulators, clocks, resets, PMU isolation, Type-C orientation, and PHY provider registration.

## Important APIs and Data Structures
Core state lives in `struct exynos5_usbdrd_phy`, with per-lane/per-protocol state in `struct phy_usb_instance`. SoC behavior is described by `struct exynos5_usbdrd_phy_drvdata` and per-instance `struct exynos5_usbdrd_phy_config`. Tuning entries use `struct exynos5_usbdrd_phy_tuning` tagged by `PTS_*` states and PHY/PCS/PMA regions. Generic PHY operations include Exynos5, Exynos7870, Exynos2200, Exynos850, GS101, and ExynosAuto v920 variants.

## Control Flow
Probe selects drvdata from OF compatible data, maps named resources, gets PMU syscon, initializes clocks and regulators, creates one generic PHY per config entry, registers Type-C orientation support where applicable, and publishes a custom xlate function. Power-on disables isolation, enables regulators and clocks, then calls SoC-specific init code. Init sequences program UTMI or PIPE3 registers, set reference clocks, deassert resets, apply tuning tables, poll lock/status bits, and handle special CR-port or PMA/PCS flows. Power-off and exit reverse resets, clocks, regulators, and PMU isolation while honoring SoC-specific ordering.

## Dependencies
The driver depends on generic PHY, platform MMIO resources, regmap/syscon PMU access, bulk clocks, regulators, reset-like register sequences, delay/polling helpers, and optional Type-C switch support. It also depends on OF compatible data to select the correct SoC register layout and number of PHY instances.

## Integration Points
USB DWC3 Exynos controllers consume the exported PHYs. Device tree compatibles select drvdata for Exynos5250/5420/5433/7/7870/850/990/2200, ExynosAuto v920 variants, and GS101. Type-C orientation callbacks affect lane orientation for supported SoCs. PMA/PCS resource names and regulator/clock names must align with board device trees.

## Risks
This file has high hardware sequencing risk: many SoCs share callbacks but require different register layouts, tuning tables, and lock conditions. Polling failures can leave PHYs partially initialized. Regulator and clock errors must unwind correctly. Type-C orientation or lane mux state can make SuperSpeed lanes unusable if configured after PHY setup. The large compatible table makes accidental drvdata mismatch a serious runtime failure.

## Test and Build Signals
Build signal is `CONFIG_PHY_EXYNOS5_USBDRD` with USB DWC3 Exynos support. Runtime signals include successful probe for each compatible, no PLL/CDR timeout diagnostics, USB2 and USB3 enumeration, role/orientation changes on Type-C designs, suspend/resume stability, and correct cleanup when power-on fails midway.
