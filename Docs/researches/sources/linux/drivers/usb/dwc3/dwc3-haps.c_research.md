# Research: sources/linux/drivers/usb/dwc3/dwc3-haps.c

## Purpose
`dwc3-haps.c` is the Synopsys HAPS PCI glue layer. It binds selected Synopsys PCI IDs, enables the PCI device, creates a child `dwc3` platform device backed by PCI BAR and IRQ resources, and supplies software-node properties needed by the common DWC3 core.

## Important APIs/Data Structures
`struct dwc3_haps` stores the child platform device and parent PCI device. `initial_properties[]` sets `snps,usb3_lpm_capable`, `snps,has-lpm-erratum`, `snps,dis_enblslpm_quirk`, and `linux,sysdev_is_parent` on the child through `dwc3_haps_swnode`. The PCI ID table matches HAPS USB3, HAPS USB3 AXI, and HAPS USB31 devices, with a class-code mask on one ID to avoid matching unrelated i.MX PCIe controllers using the same VID/PID.

## Control Flow
`dwc3_haps_probe()` enables the PCI device with managed PCI APIs, sets bus mastering, allocates private state, allocates a `dwc3` platform device, builds two resources from BAR0 and the PCI IRQ, adds those resources to the child, sets the PCI device as the parent, attaches the software node, adds the platform device, and stores private data on the PCI device. Failure removes the software node if attached and releases the platform device. Remove detaches the software node and unregisters the child.

## Dependencies
The file depends on PCI, platform-device, property/software-node, and module APIs. It does not include `core.h`; integration with DWC3 happens through platform-device naming, resources, and software properties.

## Integration Points
The child device name `"dwc3"` binds to the common DWC3 platform driver in `core.c`. The memory resource is named `"dwc_usb3"` and the IRQ resource uses the same name, matching common DWC3 expectations. `linux,sysdev_is_parent` tells the core to use the PCI parent as the DMA-capable system device, which matters for DMA masks and coherent allocations.

## Risks
Resource construction assumes BAR0 covers the complete DWC3/xHCI register layout and `pci->irq` is valid after PCI enable. If software-node cleanup runs before attachment in an error path, it should remain harmless, but resource ownership still depends on platform-device lifetime. Matching PCI class is important because one Synopsys ID collides with some i.MX PCIe controllers. The wrapper has no PM logic of its own, so PCI and child platform PM interactions rely on generic device behavior and the DWC3 core.

## Test/Build Signals
Build with PCI, software nodes, platform devices, and DWC3 core. Runtime signals include successful PCI enable and bus mastering, child `dwc3` platform device creation, common core probe using the PCI parent as `sysdev`, correct BAR/IRQ resources visible to the child, and clean child unregister on PCI remove.
