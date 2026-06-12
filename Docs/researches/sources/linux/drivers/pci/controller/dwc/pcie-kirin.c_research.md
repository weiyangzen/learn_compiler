# Research: sources/linux/drivers/pci/controller/dwc/pcie-kirin.c

## Purpose
This file implements the HiSilicon Kirin960/Kirin970 DesignWare PCIe host controller driver. It combines DWC host glue with Kirin-specific APB sideband DBI access, internal PHY support for Kirin960, external PHY support for Kirin970, per-slot PERST handling, and optional clock-request GPIO handling.

## Important APIs/data structures
`struct kirin_pcie` stores PHY type, DWC pointer, APB regmap, external PHY or internal PHY private data, DWC PERST GPIO, per-slot reset GPIOs, and per-slot clock-request GPIOs. `struct hi3660_pcie_phy` contains the Kirin960 internal PHY resources, clocks, and syscon regmaps. Key callbacks are `kirin_pcie_read_dbi()`, `kirin_pcie_write_dbi()`, `kirin_pcie_link_up()`, `kirin_pcie_start_link()`, `kirin_pcie_host_init()`, and `kirin_pcie_add_bus()`.

## Control flow
Probe allocates Kirin and DWC state, selects internal or external PHY from match data, maps APB through regmap, gets the DWC PERST GPIO, optional clock-request GPIOs, and per-slot reset GPIOs from child PCI nodes. Power-on initializes the internal PHY clocks/syscon/registers for Kirin960 or initializes and powers an external PHY for Kirin970, waits after reference clock enable, asserts DWC PERST, then calls `dw_pcie_host_init()`.

Host init installs custom bridge ops. DBI reads/writes toggle APB sideband bits before direct DWC access. `add_bus` asserts per-slot PERST after buses are created. Link start writes the LTSSM enable bit; link-up checks APB PHY status bits.

## Dependencies
The driver depends on DWC host APIs, Linux regmap/syscon, clocks, GPIO descriptors, PHY framework, OF PCI helpers, delays, and PCI bridge operations.

## Integration points
It matches `hisilicon,kirin960-pcie` and `hisilicon,kirin970-pcie`. It integrates with child PCI nodes for slot reset GPIOs and with DT/syscon compatibles for Kirin960 CRG and system controller registers.

## Risks
The internal PHY code is embedded because DT schema prevents splitting it into a PHY driver. The pipe-clock stability check treats a set status bit as timeout-worthy, so behavior is tightly coupled to Kirin960 hardware semantics. Slot parsing has a fixed maximum of three external slots.

## Test/build signals
Build signals include `module_platform_driver(kirin_pcie_driver)` and OF module table. Runtime signals include successful APB/regmap setup, PHY power-on, DWC host initialization, link status from `PCIE_LINKUP_ENABLE`, and per-slot PERST release through the custom `add_bus` callback.
