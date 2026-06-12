# Research: sources/linux/drivers/pci/controller/dwc/pcie-sophgo.c

## Purpose
This file implements the Sophgo SG2044 DesignWare PCIe Root Complex glue driver. Its main responsibilities are app-register mapping, clock enablement, legacy INTx IRQ-domain handling, wrapper MSI enablement, and disabling advertised ASPM L0s/L1 capability before generic DWC host initialization exposes the Root Port.

## Important APIs/data structures
`struct sophgo_pcie` embeds `struct dw_pcie` and stores app MMIO, enabled bulk clocks, clock count, and an INTx IRQ domain. Key APIs are `sophgo_pcie_intx_handler()`, `sophgo_intx_irq_mask()`, `sophgo_intx_irq_unmask()`, `sophgo_pcie_init_irq_domain()`, `sophgo_pcie_msi_enable()`, `sophgo_pcie_disable_l0s_l1()`, and `sophgo_pcie_host_init()`.

## Control flow
Probe allocates state, maps the `app` resource, enables all clocks with `devm_clk_bulk_get_all_enabled()`, assigns host ops, and calls `dw_pcie_host_init()`. Host init finds a named child `interrupt-controller`, obtains its IRQ, creates a four-entry linear INTx domain, chains the parent IRQ to `sophgo_pcie_intx_handler()`, disables L0s/L1 bits in the PCIe Link Capabilities register under DBI read-only override, and enables MSI delivery in the wrapper interrupt-enable register.

The chained INTx handler reads pending INTx bits from `PCIE_INT_SIGNAL`, extracts the INTx field, and dispatches each set bit to the IRQ domain. Mask/unmask operations update `PCIE_INT_EN` under the DWC Root Port raw spinlock.

## Dependencies
The driver depends on DWC host APIs, Linux clocks, platform resources, fwnode/IRQ-domain helpers, chained IRQ handlers, raw spinlocks, bitfield helpers, and PCI Express capability registers.

## Integration points
It matches `sophgo,sg2044-pcie` and registers as a built-in platform driver. The DT child `interrupt-controller` node supplies the INTx parent interrupt and fwnode for domain creation. Generic DWC code handles the rest of Root Port setup.

## Risks
The driver has no custom link-up or LTSSM callback, so it relies fully on generic DWC behavior for link management. INTx bit field positions differ between signal and enable registers, requiring correct `FIELD_PREP`/`FIELD_GET` usage. Disabling L0s/L1 changes advertised power-management capability globally.

## Test/build signals
Build signals include `builtin_platform_driver(sophgo_pcie_driver)` and OF module table. Runtime signals include all clocks enabled, app resource mapped, INTx domain creation, chained INTx dispatch, MSI enable bit set, ASPM capability bits cleared, and successful `dw_pcie_host_init()`.
