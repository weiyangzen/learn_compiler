# Research: sources/linux/drivers/usb/gadget/udc/cdns2/Kconfig

## Purpose
This Kconfig entry exposes the Cadence USBHS Device Controller UDC driver.

## Important APIs and Data Structures
The key symbol is `USB_CDNS2_UDC`, declared as a tristate option named "Cadence USBHS Device Controller". It depends on `USB_PCI`, `ACPI`, and `HAS_DMA`.

## Control Flow
When enabled, this symbol drives the cdns2 Makefile to build the PCI-based UDC module. The help text states the controller supports full-speed and high-speed USB 2.0 peripheral transfers.

## Dependencies
The entry requires PCI USB support, ACPI, and DMA support. Unlike many platform UDC drivers, this one is described as PCI based and ACPI dependent.

## Integration Points
`CONFIG_USB_CDNS2_UDC` controls the `cdns2-udc-pci.o` composite target in the local Makefile, which includes PCI, gadget, and EP0 implementation objects.

## Risks
The dependency set means the driver will not be available for non-PCI/non-ACPI instantiations without Kconfig changes. The help text notes that module builds force gadget drivers to be dynamically linked.

## Test and Build Signals
Configuration should expose `CONFIG_USB_CDNS2_UDC` only when dependencies are satisfied. A module build should produce `cdns2-udc-pci.ko`.
