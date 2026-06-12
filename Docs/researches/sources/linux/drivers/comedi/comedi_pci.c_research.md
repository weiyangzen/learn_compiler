# Research: sources/linux/drivers/comedi/comedi_pci.c

## Purpose
This file is the PCI-specific support layer for Comedi low-level drivers. It wraps common PCI enable/disable/detach behavior and coordinates registration between a Comedi driver and a Linux `pci_driver`.

## Important APIs/Data Structures
- `comedi_to_pci_dev()` converts `dev->hw_dev` back to `struct pci_dev`.
- `comedi_pci_enable()` enables the PCI device, requests regions, and marks `dev->ioenabled`.
- `comedi_pci_disable()` releases regions and disables the device if it was enabled.
- `comedi_pci_detach()` frees `dev->irq`, unmaps `dev->mmio`, and disables PCI resources.
- `comedi_pci_auto_config()` / `comedi_pci_auto_unconfig()` bridge PCI probe/remove into Comedi auto-configuration.
- `comedi_pci_driver_register()` / `comedi_pci_driver_unregister()` sequence registration of the Comedi driver and the PCI driver together.

## Control Flow
- PCI low-level drivers typically call `comedi_pci_driver_register()` from module init.
- On PCI probe, the driver's `pci_driver` can call `comedi_pci_auto_config()`, which passes the embedded `struct device` into Comedi core auto-attach.
- During detach or remove, drivers can use `comedi_pci_detach()` or `comedi_pci_auto_unconfig()` to unwind resources in the expected order.

## Dependencies
- Linux PCI core, interrupt APIs, and public Comedi PCI headers from `<linux/comedi/comedi_pci.h>`.
- Relies on broader Comedi core functions such as `comedi_auto_config()`, `comedi_auto_unconfig()`, and `comedi_driver_register()`.

## Integration Points
- Acts as the standard helper layer for PCI-backed Comedi hardware drivers.
- Couples Comedi's device model to PCI's probe/remove lifecycle without forcing every low-level driver to duplicate boilerplate.

## Risks
- `comedi_pci_enable()` and `comedi_pci_disable()` are documented as non-nestable; misuse by drivers could leak or double-release PCI resources.
- `comedi_pci_detach()` assumes `dev->mmio` is the only ioremapped region needing generic cleanup; more complex drivers need custom detach logic.

## Test/Build Signals
- Built only when `CONFIG_COMEDI_PCI_DRIVERS` selects it through the subsystem Makefile.
- Nearly every helper is `EXPORT_SYMBOL_GPL`, so link-time consumers are explicit and easy to trace.
