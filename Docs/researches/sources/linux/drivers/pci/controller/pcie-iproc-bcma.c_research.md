# Research: sources/linux/drivers/pci/controller/pcie-iproc-bcma.c

## Purpose
This file is the BCMA bus wrapper for Broadcom iProc PCIe host controllers. It adapts a BCMA core instance into the common iProc PCIe host implementation by allocating a PCI host bridge, filling `struct iproc_pcie`, providing memory resources and IRQ mapping, and delegating setup/removal to `pcie-iproc.c`.

## Important APIs/Data Structures
The wrapper uses `struct bcma_device` as the discovered hardware instance and embeds common host state in the private area of a `struct pci_host_bridge`. `iproc_bcma_pcie_map_irq()` maps PCI legacy interrupts to `bcma_core_irq(bdev, 5)`. Two early PCI fixups, `bcma_pcie2_fixup_class()`, correct wrong read-only class codes for Broadcom device IDs `0x8011` and `0x8012`.

## Control Flow
`iproc_bcma_pcie_probe()` allocates a managed host bridge, obtains its `struct iproc_pcie` private data, sets `dev`, type `IPROC_PCIE_PAXB_BCMA`, MMIO base and physical base from the BCMA device, creates a fixed 128 MiB PCIe memory resource from `addr_s[0]`, adds and requests host bridge resources, installs the IRQ mapper, stores driver data, and calls `iproc_pcie_setup()`. Removal fetches the stored common state and calls `iproc_pcie_remove()`.

## Dependencies
The file depends on the BCMA subsystem, PCI host bridge APIs, managed PCI resource requests, and the common iProc header/functions declared in `pcie-iproc.h`. It does not parse OF resources directly; resource information comes from the BCMA core.

## Integration Points
The BCMA device table matches Broadcom NS PCIe Gen2 cores via `BCMA_CORE_NS_PCIEG2`. Runtime integration is almost entirely through the common iProc code: config access, link setup, PERST handling, INTx enablement, host scan, and optional MSI are performed by `iproc_pcie_setup()`.

## Risks
The memory aperture is hard-coded to 128 MiB starting at `bdev->addr_s[0]`, so incorrect BCMA resource data directly constrains enumeration and BAR allocation. Legacy interrupt mapping assumes IRQ line 5 for the BCMA core. The class-code fixups modify global PCI behavior for matching device IDs and should remain narrow.

## Test/Build Signals
Build requires `CONFIG_BCMA`, PCI host bridge support, and the iProc common driver. Probe should fail early with `no controller registers` if `io_addr` is missing. Successful runtime signal is downstream enumeration through `iproc_pcie_setup()`, with class-code corrected for the listed Broadcom root complexes.
