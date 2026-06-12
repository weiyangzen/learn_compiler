# Research: sources/linux/arch/arm64/Kconfig.platforms

## Purpose
This file defines the arm64 platform-selection menu. It is the catalog of SoC and vendor families that the arm64 kernel can target, along with each platform’s required driver and subsystem selects.

## Important APIs/data structures
- Top-level menu: `menu "Platform selection"`.
- Platform symbols such as:
  - `ARCH_ACTIONS`, `ARCH_AIROHA`, `ARCH_SUNXI`, `ARCH_ALPINE`, `ARCH_APPLE`
  - `ARCH_BCM` submenu with `ARCH_BCM2835`, `ARCH_BCM_IPROC`, `ARCH_BCMBCA`, `ARCH_BRCMSTB`
  - `ARCH_EXYNOS`, `ARCH_K3`, `ARCH_HISI`, `ARCH_MEDIATEK`, `ARCH_MESON`
  - `ARCH_MICROCHIP` submenu with `ARCH_LAN969X`, `ARCH_SPARX5`
  - `ARCH_MVEBU`, `ARCH_NXP` submenu with `ARCH_LAYERSCAPE`, `ARCH_MXC`, `ARCH_S32`
  - additional families through `ARCH_ZYNQMP`
- Per-platform `select` clauses for timers, pinctrl drivers, PM domains, reset controllers, IRQ chips, clocks, SCMI, and arch errata.

## Control flow
- Kconfig presents a vendor/SoC menu and conditionally exposes nested submenus like Broadcom, Microchip, and NXP.
- Selecting a platform symbol pulls in the low-level infrastructure that family requires, typically pinctrl, timer, interrupt, PM-domain, or SoC-info drivers.
- Some platforms depend on others, for example `ARCH_ARTPEC` and `ARCH_TESLA_FSD` depend on `ARCH_EXYNOS`.
- The file is included from the main arm64 Kconfig and feeds architecture-wide build/config selection rather than runtime branching.

## Dependencies
- Core Kconfig symbols from drivers and generic arm64 infrastructure.
- Platform-specific driver symbols such as `PINCTRL_*`, `ARM_GIC`, `COMMON_CLK_*`, `RESET_CONTROLLER`, and various timer/IP blocks.

## Integration points
- Acts as the arm64 bridge between abstract architecture support and concrete SoC-family enablement.
- Drives which board-support and low-level drivers become available or built-in elsewhere in the tree.

## Risks
- Platform `select` chains can easily over-constrain or under-constrain a configuration if edited carelessly.
- Because many entries encode hardware family policy rather than a single feature, even small dependency changes can alter build coverage for widely used SoCs.

## Test/build signals
- Main signal is correct Kconfig visibility and dependency resolution for representative platforms.
- Successful builds for chosen vendor families and expected driver inclusion are the practical validation points.
