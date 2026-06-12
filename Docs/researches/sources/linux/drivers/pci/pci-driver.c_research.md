# Research: sources/linux/drivers/pci/pci-driver.c

## Purpose

This file implements the PCI bus driver model integration. It owns PCI driver registration, dynamic IDs, device/driver matching, probe/remove/shutdown dispatch, PCI device power-management callbacks, DMA setup, uevents, refcount helpers, and registration of the global `pci_bus_type`.

## Important APIs/Data Structures

- `struct pci_dynid` stores IDs added through sysfs or helper APIs.
- `pci_add_dynid()`, `new_id_store()`, and `remove_id_store()` manage dynamic PCI ID matching.
- `pci_match_id()` and `pci_match_device()` implement static, dynamic, and `driver_override` matching.
- Probe/remove flow is driven by `pci_device_probe()`, `pci_call_probe()`, `local_pci_probe()`, and `pci_device_remove()`.
- PM operations are collected in `pci_dev_pm_ops` and cover system suspend/resume, hibernation freeze/thaw/poweroff/restore, and runtime suspend/resume/idle.
- `__pci_register_driver()`, `pci_unregister_driver()`, `pci_dev_driver()`, `pci_dev_get()`, and `pci_dev_put()` are exported PCI driver/core APIs.
- `pci_bus_type` is the `struct bus_type` registered for all PCI devices.

## Control Flow

Driver registration fills the embedded `struct device_driver`, initializes the dynamic-ID list, and registers with the driver core. Matching first honors `driver_override`, then checks dynamic IDs, then static ID tables, including override-only entries. Sysfs `new_id` parses match fields, rejects duplicate IDs unless full driver data is supplied, validates driver data against existing IDs, adds a dynamic ID, and triggers reprobe.

Probe assigns INTx/MSI-compatible IRQ state, allocates platform IRQ resources, takes a device reference, and calls the driver probe. Probe may run on a CPU local to the device's NUMA node via a per-CPU workqueue. Remove barriers runtime PM, calls the driver's remove callback, frees IRQ resources, removes SR-IOV state, unwinds runtime PM usage, marks unknown power state when needed, and drops the device reference.

Power management layers generic PCI fixups, config-space save/restore, PME handling, bridge power-up actions, PTM suspend/resume, legacy PCI PM callbacks, modern `dev_pm_ops`, and runtime PM. Suspend paths decide whether to resume runtime-suspended devices, save state, prepare devices for sleep, and keep bridges in D0 when downstream devices require it. Resume paths restore standard config, power devices back to D0, run early/late fixups, and invoke driver callbacks.

Bus registration allocates the probe workqueue, registers `pci_bus_type`, optionally registers the PCIe port bus, and registers the bus with DMA debug. DMA configuration derives OF or ACPI DMA attributes from the host bridge, enables ACS, and attaches the default IOMMU domain unless the driver manages DMA itself.

## Dependencies

The file depends on the Linux driver core, PCI core helpers, PM runtime and system sleep frameworks, CPU hotplug and housekeeping masks, NUMA node information, SR-IOV, ACPI/OF DMA configuration, IOMMU APIs, DMA debug, kexec state, and PCIe port driver definitions.

## Integration Points

Every PCI function is represented on `pci_bus_type`, so this file is the main integration point between PCI devices and Linux device drivers. Module PCI drivers use `__pci_register_driver()`/`pci_unregister_driver()`. Sysfs exposes dynamic IDs through driver attributes and device groups from PCI core. PM core invokes `pci_dev_pm_ops`, and DMA/IOMMU layers invoke `pci_dma_configure()` and `pci_dma_cleanup()`.

## Risks

Probe/remove ordering is delicate because runtime PM usage counts, IRQ allocation, SR-IOV state, and device references must unwind consistently. Power management spans many callback styles and sleep states, so a driver that mixes legacy and modern PM or fails to save state can leave config space, PME, or bridge power state wrong. Dynamic ID parsing can bind drivers to devices they were not originally written for. DMA setup must respect `driver_managed_dma` or IOMMU domain ownership can be mismanaged.

## Test/Build Signals

- Build signal: `pci_bus_type`, driver registration exports, PM ops, and optional PCIe port bus registration link successfully.
- Probe signal: matching devices bind through static IDs, dynamic IDs, or `driver_override`; probe failures free IRQ resources and references.
- Sysfs signal: `new_id` and `remove_id` add/remove dynamic IDs and trigger reprobe behavior.
- PM signal: suspend/resume, hibernation, runtime PM, bridge D3cold, and kexec shutdown paths preserve config state and stop DMA correctly.
- DMA signal: OF/ACPI DMA attributes and IOMMU default-domain usage are configured for devices unless drivers opt into managed DMA.
