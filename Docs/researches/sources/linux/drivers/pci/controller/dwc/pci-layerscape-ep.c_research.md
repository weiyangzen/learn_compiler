# Research: sources/linux/drivers/pci/controller/dwc/pci-layerscape-ep.c

## Purpose
This file implements the NXP/Freescale Layerscape PCIe endpoint glue driver for DWC endpoint mode. It maps the platform DBI/PF LUT register space, configures endpoint-controller features, tracks link capability values that hardware loses across link events, and reports link-up/link-down notifications to PCI endpoint-function drivers.

## Important APIs/Data Structures
`struct ls_pcie_ep` stores the `struct dw_pcie *`, endpoint feature table, match-data pointer, PME interrupt, saved link capability register, and endianness flag. `struct ls_pcie_ep_drvdata` provides per-SoC function DBI offset and optional DWC ops. The main endpoint ops are `ls_pcie_ep_ops`, with `.init`, `.raise_irq`, `.get_features`, and `.get_dbi_offset`.

`ls_pcie_ep_get_features()` returns the mutable feature structure allocated at probe. `ls_pcie_ep_init()` inspects function 0 capabilities discovered by the generic EP core and reflects MSI/MSI-X support into the feature table. `ls_pcie_ep_raise_irq()` routes INTx/MSI/MSI-X requests to generic DWC helpers, using the doorbell path for MSI-X.

## Control Flow
`ls_pcie_ep_probe()` allocates driver state, `struct dw_pcie`, and feature storage, maps the `regs` memory resource as DBI/PF LUT space, sets endpoint BAR constraints, detects big-endian register access, saves the original PCIe Link Capabilities register, initializes the generic endpoint controller, initializes DWC endpoint registers, notifies endpoint core readiness, and finally enables PME/message interrupts.

`ls_pcie_ep_event_handler()` reads and clears PF0 PME/message status. On link-up, it rewrites the saved Link Capabilities value through DBI read-only override, marks PF0 config ready, and calls `dw_pcie_ep_linkup()`. On link-down, it calls `dw_pcie_ep_linkdown()`. Hot reset is logged but otherwise not handled here.

## Dependencies
The file depends on platform resources, OF match data, Linux PCI endpoint-controller APIs through the DWC EP core, generic PCI config constants, IRQ registration, and endian-aware MMIO helpers. Compatible strings cover LS1028A, LS1046A, LS1088A, LS2088A, and LX2160A endpoint variants.

## Integration Points
The driver is a thin wrapper around `dw_pcie_ep_init()`, `dw_pcie_ep_init_registers()`, `dw_pcie_ep_deinit()`, `dw_pcie_ep_linkup()`, and `dw_pcie_ep_linkdown()`. Function DBI addressing is provided to the generic EP code through `.get_dbi_offset`, with offsets differing by SoC family.

## Risks
The saved Link Capabilities repair is essential because hardware loses maximum width/speed fields on link-down or hot reset; missing this path can expose wrong PCIe capabilities after retraining. Endianness must match the PF LUT register layout. The source snapshot contains a suspicious extra `};` after the OF match table, which is a build-risk signal. Interrupt handling uses shared IRQs and returns `IRQ_NONE` only for empty status, so status-clear behavior matters for interrupt storms.

## Test/Build Signals
Build with endpoint support and each compatible’s match data. Runtime signals include successful `pci_epc_init_notify()`, PME interrupt registration by name `"pme"`, link-up/link-down notifications reaching EPF drivers, PF0 config-ready bit set after link-up, and MSI/MSI-X feature flags matching the endpoint function capabilities discovered by the generic DWC endpoint core.
