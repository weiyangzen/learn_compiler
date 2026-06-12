# Research: sources/linux/drivers/pci/controller/dwc/pcie-designware-plat.c

## Purpose
This file is the generic platform wrapper for Synopsys DesignWare PCIe controllers described directly as `"snps,dw-pcie"` or `"snps,dw-pcie-ep"`. It provides minimal RC and EP glue where no SoC-specific register sequencing is required.

## Important APIs/Data Structures
`struct dw_plat_pcie` stores the generic DWC pointer and selected device mode. `struct dw_plat_pcie_of_data` carries the mode from compatible match data. `dw_plat_pcie_host_ops` is an empty host ops table, while `pcie_ep_ops` provides endpoint IRQ raising and feature reporting.

Endpoint features use `DWC_EPC_COMMON_FEATURES` and advertise MSI and MSI-X support. `dw_plat_pcie_ep_raise_irq()` routes INTx, MSI, and MSI-X to generic DWC endpoint helpers.

## Control Flow
`dw_plat_pcie_probe()` reads match data, allocates wrapper and DWC state, stores drvdata, and dispatches by mode. RC mode checks `CONFIG_PCIE_DW_PLAT_HOST`, calls `dw_plat_add_pcie_port()`, obtains platform IRQ index 1, sets `pp->num_vectors = MAX_MSI_IRQS`, installs empty host ops, and calls `dw_pcie_host_init()`.

EP mode checks `CONFIG_PCIE_DW_PLAT_EP`, assigns endpoint ops, calls `dw_pcie_ep_init()` and `dw_pcie_ep_init_registers()`, and notifies EPC readiness with `pci_epc_init_notify()`.

## Dependencies
The driver depends on platform resource/IRQ lookup, OF match data, generic DWC host and endpoint cores, and compile-time host/EP options. It has no local clock, reset, PHY, or syscon handling.

## Integration Points
This is the most direct consumer of generic DWC code in the subset. RC integration delegates all setup to `dw_pcie_host_init()`. EP integration delegates all resource discovery, BAR/iATU setup, MSI/MSI-X, and debugfs to `pcie-designware-ep.c`.

## Risks
The RC path assumes MSI IRQ at platform IRQ index 1; bindings that provide a different IRQ layout will fail or misroute MSI. Because host ops are empty, any platform requiring custom LTSSM, reset, PHY, or DBI behavior should not use this generic wrapper unmodified. Endpoint INTx uses the generic helper, which returns unsupported unless a glue driver overrides it.

## Test/Build Signals
Build both host and endpoint configs. Runtime signals include successful match on `"snps,dw-pcie"` or `"snps,dw-pcie-ep"`, platform IRQ index 1 availability for RC, generic DWC resource parsing from DT, host enumeration, endpoint EPC creation, and MSI/MSI-X delivery through the generic endpoint helpers.
