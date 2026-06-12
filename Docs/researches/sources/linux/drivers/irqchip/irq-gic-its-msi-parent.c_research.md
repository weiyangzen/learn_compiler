# Research: sources/linux/drivers/irqchip/irq-gic-its-msi-parent.c

## Purpose
`irq-gic-its-msi-parent.c` defines MSI parent operations for GICv3 and GICv5 ITS domains. It adapts PCI MSI/MSI-X and platform MSI allocation requests into ITS-specific device IDs, optional translate frame physical addresses, allocation sizing, and teardown delegation.

## Important APIs/Data Structures
- `gic_v3_its_msi_parent_ops` and `gic_v5_its_msi_parent_ops` are exported parent operation tables.
- `its_translate_frame_address()` obtains the GICv5 ITS translate frame address from OF or IORT.
- `its_pci_msi_prepare()` and `its_v5_pci_msi_prepare()` prepare PCI MSI allocation.
- `its_pmsi_prepare()` and `its_v5_pmsi_prepare()` prepare platform MSI allocation.
- `of_pmsi_get_msi_info()` extracts platform MSI device IDs from `msi-parent` or `msi-map`.

## Control Flow
The MSI core calls the parent `init_dev_msi_info()` hook. This first delegates to `msi_lib_init_dev_msi_info()`, then replaces `msi_prepare` and `msi_teardown` based on the bus token. Prepare callbacks compute the ITS DeviceID, round vector counts to a power of two, enforce minimum sizing where required, fill scratchpad fields, and call the real parent ITS domain's `msi_prepare()`.

## Dependencies
The file depends on PCI MSI APIs, OF MSI mapping, ACPI IORT helpers, irq-msi-lib, MSI domains, and parent ITS domain operations.

## Integration Points
GICv3/GICv5 ITS drivers include the header and pass these ops to MSI parent domain creation. PCI and platform devices consume the resulting MSI domains transparently.

## Risks
Aliasing PCI bridges can force larger allocations and proxy-device flags. Device ID 0 gets a minimum 32-vector allocation for broken systems. GICv5 flows fail without a translate frame address. The code assumes parent MSI ops are present.

## Test/Build Signals
Build with PCI_MSI, ACPI, and OF combinations. Runtime signals include successful MSI domain selection for PCI and platform devices, correct RID/device-ID mapping, and valid GICv5 translate frame scratchpad values.
