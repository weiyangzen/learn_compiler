# Research: sources/linux/drivers/net/ethernet/stmicro/Kconfig

## Purpose
This Kconfig file introduces the STMicroelectronics Ethernet vendor menu and sources the STMMAC driver family configuration.

## Important APIs/Data Structures
The main symbol is `NET_VENDOR_STMICRO`, a boolean menu gate for STMicroelectronics devices. It depends on `HAS_IOMEM` and defaults to enabled.

## Control Flow
When `NET_VENDOR_STMICRO` is enabled, this file sources `drivers/net/ethernet/stmicro/stmmac/Kconfig`, making all STMMAC core, platform, PCI, and glue-driver symbols available. Disabling it hides the child options without directly changing other kernel behavior.

## Dependencies
The vendor menu depends on MMIO support through `HAS_IOMEM`, which matches the register-mapped nature of the stmmac/DWMAC drivers.

## Integration Points
This file is the parent menu connection for the `stmmac/` subtree. It must be included from the upper Ethernet Kconfig for all child symbols to be user-visible.

## Risks
Because it only gates menu visibility, accidentally disabling the vendor option can make STMMAC options disappear even though hardware-specific dependencies are otherwise met. Any new STMicro driver outside `stmmac/` would need an additional source or config entry here.

## Test/Build Signals
Menuconfig should show `NET_VENDOR_STMICRO` on MMIO-capable builds and reveal the STMMAC submenu when enabled. Kconfig lint should verify the sourced path remains valid.
