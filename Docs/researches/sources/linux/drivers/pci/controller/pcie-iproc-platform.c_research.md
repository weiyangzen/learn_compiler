# Research: sources/linux/drivers/pci/controller/pcie-iproc-platform.c

## Purpose
This file is the device-tree platform wrapper for Broadcom iProc PCIe host controllers. It maps platform resources and DT properties into `struct iproc_pcie`, then delegates core initialization, host probing, removal, and shutdown to the common iProc PCIe driver.

## Important APIs/Data Structures
The OF match table maps compatible strings to `enum iproc_pcie_type`: PAXB, PAXB v2, PAXC, and PAXC v2. Probe allocates a `pci_host_bridge` with embedded `struct iproc_pcie`, maps the controller register resource with `devm_pci_remap_cfgspace()`, and fills fields such as `base_addr`, outbound AXI offset, inbound mapping need, optional PHY, and legacy IRQ mapping policy.

## Control Flow
`iproc_pltfm_pcie_probe()` allocates host bridge/private state, reads controller resource 0, maps the MMIO block, parses optional `brcm,pcie-ob` and required `brcm,pcie-ob-axi-offset` when outbound mapping is requested, sets inbound configuration when `dma-ranges` exists, obtains optional `pcie-phy`, disables legacy IRQ mapping for PAXC variants, and calls `iproc_pcie_setup()`. On success it stores platform driver data. Remove calls `iproc_pcie_remove()`, and shutdown asserts endpoint reset through `iproc_pcie_shutdown()`.

## Dependencies
The wrapper depends on OF address/resource parsing, platform devices, PCI host bridge allocation, optional PHY support, and the common iProc API in `pcie-iproc.h`. It includes `../pci.h` indirectly through common PCI controller conventions but does not implement the host controller details itself.

## Integration Points
Device tree compatible strings are `brcm,iproc-pcie`, `brcm,iproc-pcie-paxb-v2`, `brcm,iproc-pcie-paxc`, and `brcm,iproc-pcie-paxc-v2`. DT properties `brcm,pcie-ob`, `brcm,pcie-ob-axi-offset`, `dma-ranges`, and PHY name `pcie-phy` determine common-driver behavior. The shared iProc code uses the host bridge `windows` list populated by generic PCI host parsing.

## Risks
If `brcm,pcie-ob` is present without `brcm,pcie-ob-axi-offset`, probe fails because outbound translation cannot be computed. PAXC intentionally has no legacy IRQ mapper; platforms relying on INTx for internal endpoints would not work. Incorrect compatible data selects the wrong register table and can corrupt config, MSI, or address-window programming in the common driver.

## Test/Build Signals
Build requires OF, platform, PCI host bridge, PHY, and iProc common support. Probe failure messages identify missing controller resources, failed register mapping, missing outbound offset, and common setup failure. Runtime validation should confirm config-space enumeration, optional PHY power sequencing, inbound/outbound windows when DT requests them, and shutdown reset behavior.
