# Research: sources/linux/drivers/pci/controller/cadence/pcie-cadence.c

## Purpose
This file provides common Cadence PCIe helpers shared by host, endpoint, and platform wrapper drivers: capability search, link status, Detect.Quiet timing, outbound address translation, outbound reset, PHY lifecycle, and generic noirq PM operations.

## Important APIs and Data Structures
Exported functions include `cdns_pcie_find_capability()`, `cdns_pcie_find_ext_capability()`, `cdns_pcie_linkup()`, `cdns_pcie_detect_quiet_min_delay_set()`, `cdns_pcie_set_outbound_region()`, `cdns_pcie_set_outbound_region_for_normal_msg()`, `cdns_pcie_reset_outbound_region()`, `cdns_pcie_enable_phy()`, `cdns_pcie_disable_phy()`, `cdns_pcie_init_phy()`, and `cdns_pcie_pm_ops`.

## Control Flow
Capability search uses PCI generic capability walkers over Cadence config reads. Link-up checks bit 0 of the LM base register. Outbound mapping rounds size to a power of two, writes PCI address and descriptor registers, supplies bus/device/function identity differently in RC and EP modes, applies optional `cpu_addr_fixup`, and writes CPU address registers. Normal-message mapping programs a message descriptor and fixed aperture. PHY initialization reads `phy-names`, allocates PHY and device-link arrays, gets each named PHY, creates stateless device links, stores them in `struct cdns_pcie`, and powers PHYs on. PM noirq suspend disables all PHYs; resume powers them back on.

## Dependencies
The file depends on Cadence LGA register definitions through `pcie-cadence.h`, Linux OF parsing, PHY framework, device links, PCI capability helper macros, and optional platform callbacks in `struct cdns_pcie_ops`.

## Integration Points
Cadence host and endpoint drivers call outbound and PHY helpers directly. Platform wrappers initialize `pcie->dev`, optional `pcie->ops`, and resources before invoking host/endpoint setup. The exported PM ops are referenced by the generic Cadence platform driver.

## Risks
Outbound region programming assumes nonzero sizes and power-of-two aperture support. The RC/EP identity logic is subtle: RC mode hardcodes requester ID fields, EP mode uses captured bus/device values but still sets function. PHY init cleanup only removes links created before failure; changes must preserve that indexing. `cdns_pcie_linkup()` is LGA-specific and not suitable for HPA controllers.

## Test and Build Signals
Compile coverage comes from Cadence core consumers. Runtime tests should validate capability walking, outbound memory/IO/message windows, PHY init failure unwind, PM suspend/resume PHY transitions, and address-fixup behavior.
