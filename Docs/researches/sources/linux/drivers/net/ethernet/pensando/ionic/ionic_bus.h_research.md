# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_bus.h

## Purpose
`ionic_bus.h` declares bus-specific services used by bus-neutral Ionic driver code. In this source set, the services are implemented by the PCI bus backend.

## Important APIs/Data Structures
The exported bus hooks are `ionic_bus_get_irq()`, `ionic_bus_info()`, `ionic_bus_alloc_irq_vectors()`, `ionic_bus_free_irq_vectors()`, `ionic_bus_register_driver()`, `ionic_bus_unregister_driver()`, `ionic_bus_map_dbpage()`, and `ionic_bus_unmap_dbpage()`.

## Control Flow
Core driver code calls the registration functions from module init/exit, asks the bus layer to allocate and free MSI-X vectors during LIF setup/teardown, resolves a Linux IRQ number for an Ionic interrupt index, obtains a printable bus name for logs/debugfs/ethtool, and maps/unmaps doorbell pages as queues are configured.

## Dependencies
The declarations rely on `struct ionic` from the core driver state. The PCI implementation depends on Linux PCI APIs such as `pci_irq_vector()`, `pci_alloc_irq_vectors()`, `pci_iomap_range()`, and `pci_register_driver()`.

## Integration Points
`ionic_bus_pci.c` implements this interface. `ionic_main.c`, `ionic_lif.c`, `ionic_debugfs.c`, and `ionic_ethtool.c` consume parts of it for driver registration, IRQ setup, bus info reporting, debugfs device naming, and queue doorbell mapping.

## Risks
The abstraction is thin and assumes PCI semantics, especially MSI-X vector allocation and BAR-backed doorbell pages. If another bus were added, all callers relying on PCI-specific BAR indexing or IRQ behavior would need careful audit.

## Test/Build Signals
Build signals are resolved references from core Ionic objects to the PCI bus implementation. Runtime signals include successful MSI-X allocation, correct IRQ vector lookup, valid bus names in ethtool/debugfs, and working queue doorbell page mappings.
