# Research: sources/linux/drivers/pci/endpoint/Makefile

## Purpose
This Makefile selects the PCI endpoint core, configfs frontend, endpoint memory management, endpoint function subdirectory, and MSI-doorbell support based on Kconfig symbols.

## Important APIs/data structures
- `obj-$(CONFIG_PCI_ENDPOINT_CONFIGFS) += pci-ep-cfs.o` builds the configfs frontend.
- `obj-$(CONFIG_PCI_ENDPOINT) += pci-epc-core.o pci-epf-core.o pci-epc-mem.o functions/` builds the core endpoint libraries and endpoint function drivers.
- `obj-$(CONFIG_PCI_ENDPOINT_MSI_DOORBELL) += pci-ep-msi.o` builds the MSI-doorbell helper.

## Control flow
There is no runtime control flow. This is build-time composition for the endpoint subsystem.

## Dependencies
- Controlled by symbols defined in `drivers/pci/endpoint/Kconfig`.
- The `functions/` directory is included only when endpoint core support is enabled.
- Endpoint function objects are selected by the nested functions Makefile.

## Integration points
- Ensures endpoint controller core, endpoint function core, and endpoint memory allocator are built together.
- Bridges top-level endpoint Kconfig choices to endpoint function driver builds.
- Adds optional configfs and MSI-doorbell objects that expose or extend endpoint functionality.

## Risks
- Endpoint function drivers depend on `pci-epf-core.o`; omitting `CONFIG_PCI_ENDPOINT` excludes the whole function subdirectory.
- Build failures can occur if a selected endpoint function assumes configfs or MSI-doorbell support that is not actually enabled.

## Test/build signals
- Confirm object inclusion for `CONFIG_PCI_ENDPOINT`, `CONFIG_PCI_ENDPOINT_CONFIGFS`, and `CONFIG_PCI_ENDPOINT_MSI_DOORBELL`.
- A successful endpoint-enabled build should compile `pci-epc-core.o`, `pci-epf-core.o`, `pci-epc-mem.o`, and selected function drivers.
