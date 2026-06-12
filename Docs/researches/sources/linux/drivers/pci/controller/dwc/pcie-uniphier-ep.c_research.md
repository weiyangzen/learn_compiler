# Research: sources/linux/drivers/pci/controller/dwc/pcie-uniphier-ep.c

## Purpose
This file implements UniPhier PCIe endpoint support on top of the DesignWare endpoint framework. It configures UniPhier glue registers for EP mode, manages clocks/resets/PHY, toggles LTSSM, and implements endpoint INTx/MSI generation.

## Important APIs and Data Structures
`struct uniphier_pcie_ep_priv` stores the glue MMIO base, embedded `dw_pcie`, link and optional GIO clocks/resets, PHY, and SoC data. `struct uniphier_pcie_ep_soc_data` describes whether GIO resources exist, optional init/wait hooks, and EPC feature data. `uniphier_pcie_ep_ops` exposes IRQ raising and feature reporting.

## Control Flow
Probe obtains the SoC match data, maps the `link` resource, gets optional GIO resources depending on SoC, gets link clock/reset and optional PHY, then calls `uniphier_pcie_ep_enable()`. Enable turns on clocks, deasserts resets, runs SoC init, asserts glue PHY reset, initializes the PHY, deasserts glue PHY reset, and optionally waits for PIPE clock. Probe then initializes the DesignWare endpoint core, initializes endpoint registers, and notifies EPC init. Link start/stop toggles `PCL_APP_LTSSM_ENABLE`.

## Dependencies
The file depends on the DesignWare endpoint framework, Linux PHY/clock/reset APIs, OF match data, bitfield helpers, and PCI endpoint feature structures. It supports `socionext,uniphier-pro5-pcie-ep` and `socionext,uniphier-nx1-pcie-ep` through local data tables.

## Integration Points
Endpoint function drivers consume the EPC features and IRQ raising callbacks. The SoC-specific init hooks program mode, PERST# behavior, auxiliary power detection, and clock request behavior before DWC endpoint initialization. The optional PHY and GIO resources come from device tree.

## Risks
The error path in `uniphier_pcie_ep_enable()` must keep clocks, resets, and PHY balanced; regressions can leave GIO or link reset deasserted. INTx is a short pulse controlled by a fixed delay and assumes `pci_epc_raise_irq()` serialization. The default case in `uniphier_pcie_ep_raise_irq()` logs an unknown IRQ type but returns 0, which can hide unsupported IRQ requests.

## Test and Build Signals
Build signals include successful compilation with endpoint PCI support and DesignWare endpoint symbols. Runtime signals include PIPE clock wait success on NX1, `dw_pcie_ep_init()` and `dw_pcie_ep_init_registers()` success, endpoint function binding, and observable INTx/MSI interrupts from a root complex.
