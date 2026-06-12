# Research: sources/linux/drivers/pci/controller/dwc/pci-dra7xx.c

## Purpose
This file is the TI DRA7xx DesignWare PCIe wrapper supporting both root complex and endpoint modes. It controls TI wrapper registers, PHYs, lane configuration, interrupts, MSI/INTx handling, endpoint IRQ generation, runtime PM, and integration with the DesignWare core.

## Important APIs and Data Structures
`struct dra7xx_pcie` stores the `dw_pcie` pointer, TI config base, PHY list, INTx IRQ domain, optional clock, and current DWC mode. `struct dra7xx_pcie_of_data` selects RC/EP mode and lane-selection mask. `dw_pcie_ops` supplies CPU address fixup, start/stop link, and link-up callbacks. Host ops provide `.init`; endpoint ops provide `.init`, `.raise_irq`, and `.get_features`.

## Control Flow
Probe reads match data, allocates wrapper and `dw_pcie`, maps `ti_conf`, gets PHY names and optional clock, links to PHY devices, optionally configures two-lane mode, powers PHYs, enables runtime PM, gets optional reset GPIO, disables LTSSM, selects RC or EP device type, applies unaligned-access erratum workaround, and initializes either host or endpoint DesignWare core. It then requests the main wrapper IRQ. Host mode initializes INTx/MSI IRQ domain, maps `rc_dbics`, and calls `dw_pcie_host_init()`. EP mode maps `ep_dbics` and `ep_dbics2`, initializes endpoint registers, and notifies endpoint core. Shutdown stops link, disables PM/PHY/clock.

## Dependencies
The driver depends on DWC core APIs, PHY framework with `pcie-phyN` names, optional clock, GPIO, runtime PM, syscon/regmap properties for lane selection and unaligned access, platform IRQs, and Kconfig symbols `PCI_DRA7XX_HOST` or `PCI_DRA7XX_EP`.

## Integration Points
Compatible strings bind generic DRA7 plus DRA746/DRA726 RC/EP variants. Host integration uses Linux IRQ domains for INTx and the DWC MSI domain. Endpoint integration advertises linkup notifier and MSI capability, and raises wrapper INTx/MSI messages through TI registers.

## Risks
The MSI chained handler loops until all MSI status bits are clear, with an explicit flood guard; changing that can lose interrupts or lock in IRQ context. Two-lane setup failure silently falls back to x1. Errata i870 unaligned access workaround is optional in RC mode but mandatory in EP mode. Cleanup must preserve PHY/device-link and runtime PM ordering.

## Test and Build Signals
Kconfig builds this through `CONFIG_PCI_DRA7XX` selected by host or endpoint options. Test signals include RC enumeration, endpoint function operation, MSI and INTx delivery, link-up event notification, two-lane DT configuration, erratum syscon handling, suspend/resume, and shutdown link stop.
