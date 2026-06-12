# Research: sources/linux/drivers/usb/cdns3/cdnsp-pci.c

## Purpose
This file is the PCI glue for Cadence CDNSP/USBSSP hardware. It binds PCI functions, maps device/host/OTG resources into a shared `struct cdns`, supplies the CDNSP gadget initializer, configures platform-specific APB timeout override, and wires PCI power-management callbacks to the common Cadence role framework.

## Important APIs/Data Structures
The main callbacks are `cdnsp_pci_probe()`, `cdnsp_pci_remove()`, `cdnsp_pci_suspend()`, and `cdnsp_pci_resume()`. `cdnsp_get_second_fun()` locates the companion PCI function. Static data includes PCI BAR and function-number constants, driver names, `CHICKEN_APB_TIMEOUT_VALUE`, `cdnsp_pci_pm_ops`, `cdnsp_pci_ids`, and `cdnsp_pci_driver`.

## Control Flow
Probe rejects unexpected function numbers and xHCI-class functions, enables the PCI device, locates or allocates the shared `struct cdns`, and fills resources depending on whether the probed function is host/device or OTG. Function 0 maps the device BAR, records device IRQ, and prepares xHCI resources; the OTG function records OTG resource and IRQ. When the companion function is already enabled, probe attaches gadget initialization and calls `cdns_init()`. Remove reverses runtime wake state and either removes the shared CDNS instance or frees it if the companion has not initialized it.

## Dependencies
The file depends on Linux PCI, platform device, DMA mapping, module, slab, and PM APIs. It includes local `core.h` for `struct cdns` and common role helpers, plus `gadget-export.h` for `cdnsp_gadget_init()`.

## Integration Points
This is the handoff from PCI enumeration to the common Cadence dual-role core and the CDNSP gadget driver. It creates the memory and IRQ resources used later by the gadget and host roles, and runtime/system sleep callbacks call `cdns_suspend()`, `cdns_resume()`, and `cdns_set_active()`.

## Risks
The two-function coordination is delicate: probe may run for either function first, and ownership of the shared `struct cdns` depends on whether the companion device is enabled. Incorrect BAR mapping or class filtering can bind to the wrong function. `pci_dev_put()` must match companion references. Resume takes `cdns->lock` around common resume.

## Test/Build Signals
Build signals include successful PCI ID references and module registration through `module_pci_driver()`. Runtime signals include probe on supported Cadence IDs, mapped device/OTG resources, successful `cdns_init()` once both functions are available, wake-capable PM behavior, and clean remove after either function unbinds.
