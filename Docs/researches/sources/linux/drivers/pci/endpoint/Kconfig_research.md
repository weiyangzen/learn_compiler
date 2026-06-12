# Research: sources/linux/drivers/pci/endpoint/Kconfig

## Purpose
This Kconfig file defines the top-level PCI Endpoint support menu. It enables the endpoint core library, configfs endpoint management, MSI-doorbell support, and includes endpoint-function driver configuration.

## Important APIs/data structures
- `config PCI_ENDPOINT` enables the PCI endpoint controller and function libraries.
- `config PCI_ENDPOINT_CONFIGFS` enables configfs-based endpoint function configuration and EPC binding.
- `config PCI_ENDPOINT_MSI_DOORBELL` enables endpoint MSI interrupt-controller use as a root-complex-triggered doorbell.
- `source "drivers/pci/endpoint/functions/Kconfig"` imports endpoint function driver symbols.

## Control flow
There is no runtime control flow. Build-time selection starts with `PCI_ENDPOINT`, optionally adds configfs and MSI-doorbell support, and then delegates function-driver selection to the nested functions Kconfig.

## Dependencies
- `PCI_ENDPOINT` depends on `HAVE_PCI`.
- `PCI_ENDPOINT_CONFIGFS` depends on `PCI_ENDPOINT` and selects `CONFIGFS_FS`.
- `PCI_ENDPOINT_MSI_DOORBELL` depends on `PCI_ENDPOINT` and `GENERIC_MSI_IRQ`.
- Function-driver options depend on the sourced functions Kconfig.

## Integration points
- Drives the endpoint Makefile object selection in `drivers/pci/endpoint/Makefile`.
- Enables infrastructure used by endpoint functions such as `pci-epf-mhi.c` and `pci-epf-ntb.c`.
- Configfs support is the user-facing configuration plane for many endpoint functions.

## Risks
- Enabling endpoint functions without the required endpoint controller support leaves no runtime bind target.
- Configfs is required by several endpoint function drivers; disabling it limits manual provisioning.
- MSI-doorbell support depends on generic MSI IRQ infrastructure and endpoint-controller hardware support.

## Test/build signals
- Build configurations should cover `PCI_ENDPOINT=y`, `PCI_ENDPOINT_CONFIGFS=y`, and `PCI_ENDPOINT_MSI_DOORBELL=y` where architecture support exists.
- Menuconfig visibility should show endpoint function options under the PCI Endpoint menu.
