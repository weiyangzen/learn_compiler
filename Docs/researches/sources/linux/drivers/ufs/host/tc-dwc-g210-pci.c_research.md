# Research: sources/linux/drivers/ufs/host/tc-dwc-g210-pci.c

## Purpose
This is the PCI glue driver for the Synopsys DesignWare G210 UFS test chip. It binds Synopsys PCI IDs, maps BAR0, allocates a UFS host, selects the 20-bit or 40-bit MPHY initialization routine, and hands the controller to generic UFSHCD.

## Important APIs/Data Structures
The central data is `tc_dwc_g210_pci_hba_vops`, whose `.link_startup_notify` uses `ufshcd_dwc_link_startup_notify` and whose `.phy_initialization` is set at probe time. The `tc_type` module parameter selects `tc_dwc_g210_config_20_bit()` or `tc_dwc_g210_config_40_bit()`. The PCI ID table matches Synopsys device IDs `0xB101` and `0xB102`.

## Control Flow
Probe rejects loading unless `tc_type` is `20` or `40`. It enables the PCI device with `pcim_enable_device()`, sets bus master, maps BAR0 with `pcim_iomap_region()`, allocates `struct ufs_hba`, assigns variant ops, and calls `ufshcd_init()` with the mapped MMIO base and IRQ. Remove forbids runtime PM, resumes the device reference, and calls `ufshcd_remove()`.

## Dependencies
The driver depends on PCI, runtime PM, UFSHCD core APIs, DWC variant helpers, and the shared G210 configuration routines from `tc-dwc-g210.c`.

## Integration Points
It is built by `CONFIG_SCSI_UFS_DWC_TC_PCI` alongside `ufshcd-dwc.o` and `tc-dwc-g210.o`. It integrates with generic UFSHCD through direct `ufshcd_alloc_host()`/`ufshcd_init()` rather than the platform helper.

## Risks
The global mutable `tc_dwc_g210_pci_hba_vops` is modified during probe based on `tc_type`; multiple devices of different widths cannot be represented independently. Forgetting the module parameter makes probe fail with `-EPERM`. PCI IRQ/MMIO assumptions are fixed to BAR0 and `pdev->irq`.

## Test/Build Signals
Build with `CONFIG_SCSI_UFS_DWC_TC_PCI=m/y`. Runtime probe should log a clear failure when `tc_type` is absent and should reach UFSHCD initialization when the module parameter, PCI ID, BAR mapping, and IRQ are valid.
