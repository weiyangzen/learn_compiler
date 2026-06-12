# Research: sources/linux/drivers/pci/controller/dwc/pcie-uniphier.c

## Purpose
This file implements the UniPhier PCIe root-complex driver using the DesignWare host framework. It configures UniPhier glue registers, initializes clocks/reset/PHY, manages LTSSM, detects link state, and provides a chained INTx interrupt domain.

## Important APIs and Data Structures
`struct uniphier_pcie` embeds `struct dw_pcie` and stores glue MMIO base, clock, reset, PHY, and INTx IRQ domain. `uniphier_pcie_host_ops` supplies host initialization, and `dw_pcie_ops` supplies link start/stop/link-up callbacks. The INTx path uses `uniphier_pcie_irq_chip`, `uniphier_intx_domain_ops`, and `uniphier_pcie_irq_handler()`.

## Control Flow
Probe maps the `link` resource, gets clock/reset/optional PHY, enables the host hardware, assigns host ops, and calls `dw_pcie_host_init()`. Hardware enable turns on the clock, deasserts reset, configures RC mode, asserts and deasserts PERST#, initializes the PHY, and waits for PIPE clock. Host init parses the `legacy-interrupt-controller` child, maps the parent IRQ, creates a four-line INTx domain, installs a chained handler, and enables glue interrupts. Link start and stop toggle LTSSM.

## Dependencies
The driver depends on DesignWare host support, PHY, clock, reset, OF IRQ parsing, irqdomain and chained IRQ infrastructure, and UniPhier glue register definitions. It uses optional PHY retrieval to support platforms without a separate PHY object.

## Integration Points
It binds to `socionext,uniphier-pcie`. The child `legacy-interrupt-controller` node is required for legacy INTx delivery. DesignWare handles PCI host enumeration while this driver provides LTSSM, link state, and INTx interrupt plumbing.

## Risks
Missing `legacy-interrupt-controller` data fails host initialization even if MSI-only systems might not need legacy INTx. The chained handler logs only debug messages for PME/AER-like status bits and mainly forwards INTx. PHY and reset cleanup are present on enable failure but there is no remove path, consistent with builtin platform driver usage.

## Test and Build Signals
Build signals include successful compilation with DWC host and IRQ domain support. Runtime signals include PIPE clock becoming alive, link-up requiring both RDLH and XMLH status bits, creation of the INTx domain, successful `dw_pcie_host_init()`, and enumeration of devices behind the UniPhier root port.
