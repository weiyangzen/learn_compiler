# Research: sources/linux/arch/s390/pci/pci.c

## Purpose
Implements the core of the s390 zPCI subsystem: device lifetime management, configuration-space access, BAR/iomap resource setup, function enable/disable/reset flows, domain allocation, subsystem initialization, and hotplug-oriented device state transitions.

## Important APIs/Data Structures
- Global device registry: `zpci_list`, `zpci_list_lock`, `zpci_add_remove_lock`.
- BAR/iomap state: `zpci_iomap_bitmap`, `zpci_iomap_start`, `have_mio` static key.
- Core device APIs: `zpci_create_device()`, `zpci_add_device()`, `zpci_release_device()`, `zpci_enable_device()`, `zpci_disable_device()`, `zpci_reenable_device()`, `zpci_hot_reset_device()`.
- Config-space/backend helpers: `zpci_cfg_load()`, `zpci_cfg_store()`, `pci_read()`, `pci_write()`, `pci_iomap*()`, `pci_iounmap()`.
- Resource/domain management: `zpci_setup_bus_resources()`, `zpci_cleanup_bus_resources()`, `zpci_alloc_domain()`, `zpci_free_domain()`.
- Init path: `pci_base_init()` plus `pcibios_setup()` argument parsing.

## Control Flow
Boot initialization checks facilities, optionally enables MIO addressing, initializes debug/memory/IRQ support, scans platform devices via CLP, and registers firmware sysfs state before marking PCI initialized. Each discovered function is represented by a `struct zpci_dev`, queried for properties, optionally attached to a virtual PCI bus, and inserted into the global list with refcounting. Runtime access to config space or BARs routes either through MIO direct mappings or function-handle cookies, depending on `have_mio`. Device enable/disable and reset paths coordinate CLP calls, IRQ setup, IOAT/IOMMU registration, function-measurement blocks, and bus-resource mappings. Removal transitions reserved devices out of the global list and frees resources once references drain.

## Dependencies
- Generic PCI core, hotplug/resource logic, and optional sysfs/SR-IOV support.
- s390 CLP, PCI instruction, DMA/IOMMU, AIRQ, and facility infrastructure.
- Companion subsystem files listed in the same directory Makefile, especially bus, IRQ, MMIO, debug, and IOV helpers.

## Integration Points
- Serves as the main s390 PCI bridge between firmware/platform discovery and the generic Linux PCI subsystem.
- Exports multiple symbols consumed by other s390 PCI slices and drivers, including domain queries, IOAT registration helpers, error reporting, and device reset/error-state operations.
- The `pnet` helper reads `zpci_dev->util_str` populated by this subsystem.

## Risks
- Lifetime rules are nontrivial: device list membership, `kref`, add/remove locking, and reserved-state teardown must stay consistent under hotplug and error paths.
- The MIO versus function-handle access split affects mapping, unmapping, iomap cookies, and writecombine behavior; partial divergence is easy to introduce.
- Reset/error recovery sequences must preserve IRQ and IOMMU state across low-level function reenablement.

## Test/Build Signals
- `subsys_initcall_sync(pci_base_init)` is the subsystem activation point.
- Kernel command-line options handled by `pcibios_setup()` (`off`, `nomio`, `force_floating`, `norid`) provide runtime configuration coverage.
- Facility checks for 69 and 71 gate subsystem availability; boot logs around unsupported hardware, initialization failures, and function operations are the primary runtime signals.
