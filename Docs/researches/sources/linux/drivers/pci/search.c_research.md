# Research: sources/linux/drivers/pci/search.c

## Purpose
This file implements PCI bus and device lookup helpers plus DMA requester-ID alias iteration. It provides exported search APIs used by drivers and PCI core code to find buses, devices, classes, and subsystem IDs while preserving reference-counting rules.

## Important APIs and Data Structures
- `DECLARE_RWSEM(pci_bus_sem)` protects global PCI bus lists and per-bus device lists during traversal.
- `pci_for_each_dma_alias()` walks a device, explicit DMA alias masks, and upstream bridges to report all requester IDs that may alias DMA.
- `pci_find_bus()` and `pci_find_next_bus()` locate root/subordinate buses in `pci_root_buses`.
- `pci_get_slot()` and `pci_get_domain_bus_and_slot()` return refcounted `struct pci_dev *` objects for BDF lookups.
- `pci_get_subsys()`, `pci_get_device()`, `pci_get_device_reverse()`, `pci_get_class()`, `pci_get_base_class()`, and `pci_dev_present()` wrap `struct pci_device_id` matching.

## Control Flow
DMA alias discovery first normalizes the device through `pci_real_dma_dev()`, reports its own requester ID, reports any `dma_alias_mask` entries, then climbs parent buses until the root bus. PCIe bridge type and device flags decide whether the alias is the bridge BDF, subordinate bus/function zero, or no extra alias.

Bus lookup starts from global root buses, then recursively checks child buses with `pci_do_find_bus()`. Device ID lookup delegates to the driver core via `bus_find_device()` or `bus_find_device_reverse()`, converts the returned `struct device` to `struct pci_dev`, and drops the prior `from` reference.

## Dependencies
The file depends on PCI core lists and helpers from `<linux/pci.h>` and local `pci.h`, including `pci_root_buses`, `pci_domain_nr()`, `pci_match_one_device()`, `for_each_pci_dev()`, bridge type helpers, and refcount helpers. It also relies on the driver model `pci_bus_type` for ID/class searches.

## Integration Points
The exported lookup APIs are consumed broadly by drivers, sysfs/proc paths, hotplug, VGA arbitration, and legacy syscalls. `pci_bus_sem` is a cross-file lock used by slot management and resource assignment code. DMA alias iteration integrates with IOMMU and DMA mapping paths that must program translations for all possible requester IDs.

## Risks
Callers must balance returned device references with `pci_dev_put()`. `pci_dev_present()` intentionally returns only a stale-prone hint without holding a reference after return. DMA alias logic is highly dependent on bridge flags and PCIe type interpretation; incorrect aliases can break IOMMU isolation or DMA routing.

## Test/Build Signals
Compile coverage requires PCI core enabled. Runtime signals include successful BDF/class lookups through driver probing, sysfs, legacy config access, and correct IOMMU group/requester-ID behavior on PCIe-to-PCI and bridge-aliasing topologies.
