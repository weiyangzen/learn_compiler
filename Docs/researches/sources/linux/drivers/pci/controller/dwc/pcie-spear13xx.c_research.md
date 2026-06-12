# Research: sources/linux/drivers/pci/controller/dwc/pcie-spear13xx.c

## Purpose
This file is the ST SPEAr13xx PCIe root-complex glue driver for a DesignWare PCIe controller. It manages the SPEAr application register block, PHY and clock setup, MSI interrupt forwarding, link enablement, and root-port initialization.

## Important APIs and Data Structures
`struct spear13xx_pcie` stores a DesignWare pointer, application register base, PHY, and clock. `struct pcie_app_reg` models the SPEAr application control/status registers. The relevant operation tables are `dw_pcie_ops` for `.link_up` and `.start_link`, and `spear13xx_pcie_host_ops` for host initialization. `spear13xx_pcie_irq_handler()` forwards MSI interrupts to `dw_handle_msi_irq()`.

## Control Flow
`spear13xx_pcie_probe()` allocates the wrapper and `dw_pcie`, gets the `pcie-phy`, initializes it, enables the controller clock, optionally limits link speed to Gen1 through `st,pcie-is-gen1`, and calls `spear13xx_add_pcie_port()`. Port setup retrieves and requests the shared IRQ, assigns host ops, disables a separate MSI IRQ by setting `pp->msi_irq[0]` to `-ENODEV`, and enters `dw_pcie_host_init()`. Host init derives `app_base` from `dbi_base + 0x2000`, forces Max Read Request Size to 128 bytes, writes vendor/device IDs, and enables MSI interrupts. Link start writes RC mode, MSI control, LTSSM enable, and translation enable bits into `app_ctrl_0`.

## Dependencies
The file depends on the DesignWare host layer, Linux PHY and clock APIs, shared IRQ handling, PCI MSI support when enabled, and DT compatibility data. It directly relies on DBI layout assumptions because the app register block is derived relative to DBI.

## Integration Points
It binds to `st,spear1340-pcie`. DesignWare uses its link callbacks, and the platform IRQ handles both controller status and MSI delivery. Device tree must supply a `pcie-phy`, a clock, an IRQ, and optionally `st,pcie-is-gen1`.

## Risks
The code calls `phy_init()` without checking the return value, so PHY initialization failures may surface later as clock or link failures. `BUG_ON(!IS_ENABLED(CONFIG_PCI_MSI))` in the IRQ handler is severe if an MSI bit appears without MSI support. The app register mapping by `dbi_base + 0x2000` is a hard-coded layout contract. Cleanup on probe failure disables the clock but does not call `phy_exit()`.

## Test and Build Signals
Build signals include successful compilation with `pcie-designware.h`, IRQ, PHY, and OF support. Runtime signals include successful IRQ registration, `dw_pcie_host_init()` success, `XMLH_LINK_UP` returning true, MSI interrupts being handled by `dw_handle_msi_irq()`, and endpoint enumeration behind the root port.
