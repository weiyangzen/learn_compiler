# Research: sources/linux/drivers/net/ethernet/synopsys/dwc-xlgmac-pci.c

## Purpose
This file is the PCI bus glue for the Synopsys DWC XLGMAC core driver.

## Important APIs/Data Structures
It registers a `struct pci_driver` through `module_pci_driver()`. The probe path fills `struct xlgmac_resources` with IRQ and MMIO base, then calls `xlgmac_drv_probe()`. The device table matches `PCI_VENDOR_ID_SYNOPSYS` device ID `0x7302`.

## Control Flow
PCI probe enables the device with managed PCI helpers, scans BARs for the first non-empty resource, maps that BAR with `pcim_iomap_regions()`, enables bus mastering, stores IRQ and mapped address in a resource struct, and delegates to the core probe. Remove delegates to `xlgmac_drv_remove()`.

## Dependencies
It depends on PCI core APIs, managed PCI resource mapping, module PCI registration, and the shared XLGMAC core declarations.

## Integration Points
Compiled only when `CONFIG_DWC_XLGMAC_PCI` is enabled. It is linked into the core driver object by the local Makefile and provides the bus-specific entry to `dwc-xlgmac-common.c`.

## Risks
If no BAR has a nonzero resource length, `i` can reach `PCI_STD_NUM_BARS` and later index the iomap table out of range. The probe maps only the first non-empty BAR and assumes it is the MAC register block. It does not request MSI/MSI-X or per-channel IRQ resources.

## Test/Build Signals
Build with PCI support enabled. Runtime signals include PCI ID match, successful BAR mapping, bus mastering enabled, valid IRQ, netdev registration through core probe, and clean remove.
