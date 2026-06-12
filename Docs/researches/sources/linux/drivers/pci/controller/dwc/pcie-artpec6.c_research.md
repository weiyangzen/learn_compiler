# Research: sources/linux/drivers/pci/controller/dwc/pcie-artpec6.c

## Purpose
This file implements Axis ARTPEC-6 and ARTPEC-7 PCIe glue for both root-complex and endpoint DesignWare modes. It provides syscon/PHY register sequencing, variant-specific resets and PHY readiness polling, CPU-address fixups, and endpoint IRQ/features.

## Important APIs/Data Structures
`struct artpec6_pcie` stores the generic DWC pointer, `axis,syscon-pcie` regmap, PHY MMIO base, ARTPEC variant, and RC/EP mode. `struct artpec_pcie_of_data` selects variant and mode from compatible data.

The DWC ops table supplies `.cpu_addr_fixup`, `.start_link`, and `.stop_link`. Host ops use `artpec6_pcie_host_init()`. Endpoint ops use `artpec6_pcie_ep_init()`, `artpec6_pcie_raise_irq()`, and `artpec6_pcie_get_features()`.

## Control Flow
`artpec6_pcie_probe()` reads compatible match data, allocates state, maps `"phy"`, resolves the syscon regmap, stores drvdata, and dispatches by mode. RC mode sets host ops and calls `dw_pcie_host_init()`. EP mode clears device-type bits, sets EP ops, calls `dw_pcie_ep_init()` and `dw_pcie_ep_init_registers()`, then notifies EPC readiness.

Both RC and EP initialization reset the core, initialize PHY registers, deassert reset, and wait for PHY readiness. ARTPEC-6 waits for NOC idle exit and PLL lock; ARTPEC-7 selects external/internal refclk, manages NOC reset semantics, and waits for TX/RX ACK deassertion. Link start/stop toggles `PCIECFG_LTSSM_ENABLE`.

## Dependencies
The file depends on syscon/regmap, platform MMIO resources, generic DWC host/endpoint APIs, PCI endpoint-controller APIs, and compile-time options `CONFIG_PCIE_ARTPEC6_HOST` and `CONFIG_PCIE_ARTPEC6_EP`. Compatibles cover ARTPEC6/7 RC and EP variants.

## Integration Points
`artpec6_pcie_cpu_addr_fixup()` is consumed by `dw_pcie_parent_bus_offset()` in the generic DWC resource code for both RC config space and EP address space. Generic DWC host and endpoint code handle iATU, BARs, MSI, link wait, and debugfs after ARTPEC hardware init.

## Risks
PHY sequencing is timing-sensitive and variant-specific. Endpoint mode rejects INTx and only supports MSI through the generic DWC helper. CPU-address fixup subtracts `pp->cfg0_base` or `ep->phys_base`, so resource initialization order matters. ARTPEC-7 N_FTS values are forced to 180 in host init and should be preserved if link training is touched.

## Test/Build Signals
Build all four compatible modes when host/EP options are enabled. Runtime signals include syscon phandle resolution, PHY MMIO mapping, PLL/ACK wait completion without error logs, correct parent-bus-offset diagnostics from the generic DWC core, RC link-up, and endpoint `pci_epc_init_notify()` with MSI-only IRQ support.
