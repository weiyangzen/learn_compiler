# Research: sources/linux/drivers/phy/samsung/phy-exynos-pcie.c

## Purpose
This file implements the Exynos5433 PCIe PHY provider. It programs PMU isolation, FSYS sysreg resets, reference clock selection, and PHY tuning registers needed before the PCIe controller uses the link.

## Important APIs and Data Structures
`struct exynos_pcie_phy` stores the MMIO PHY base plus PMU and FSYS regmaps. `exynos5433_pcie_phy_init()` performs the register sequence, and `exynos5433_pcie_phy_exit()` gates refclk and isolates the PHY. `exynos5433_phy_ops` exposes these as generic PHY `.init` and `.exit` callbacks.

## Control Flow
Probe maps the PHY resource, gets `samsung,pmu-syscon` and `samsung,fsys-sysreg`, creates one generic PHY, and registers an OF PHY provider. Init disables PMU isolation, clears low-power/refclk gating state, asserts resets, writes many PHY tuning offsets, then releases PHY and MAC reset. Exit re-enables refclk gating and PMU isolation.

## Dependencies
The driver depends on OF platform probing, generic PHY, regmap/syscon, and MMIO access. It is built as a bool driver through the Samsung Kconfig.

## Integration Points
The OF compatible is `samsung,exynos5433-pcie-phy`. The PCIe controller consumes the PHY via the generic PHY framework and relies on FSYS/PMU phandles for shared system registers.

## Risks
The init sequence is order-sensitive and contains hard-coded magic tuning values. There is no polling for PLL or link readiness in this file, so failures surface later in PCIe bring-up. Missing PMU or FSYS regmaps abort probe.

## Test and Build Signals
Build signal is `CONFIG_PHY_EXYNOS_PCIE`. Runtime signals are successful PHY provider registration, PCIe controller init calling `.init`, and link training succeeding after the Exynos5433 tuning sequence.
