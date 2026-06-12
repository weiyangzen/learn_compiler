# Research: sources/linux/drivers/pci/probe.c

## Purpose

This file is the central PCI enumeration and setup path. It allocates and registers host bridges and buses, scans devices and subordinate bridges, sizes BARs, records bridge windows, initializes PCI/PCIe capabilities, configures selected PCIe features, and exposes rescan and hotplug helpers used by the rest of the PCI core.

## Important APIs and Data Structures

- Global bus state includes `pci_root_buses`, `pci_domain_busn_res_list`, `busn_resource`, `pcibus_class`, and `pci_rescan_remove_lock`.
- Host bridge APIs include `pci_alloc_host_bridge()`, `devm_pci_alloc_host_bridge()`, `pci_register_host_bridge()`, `pci_create_root_bus()`, `pci_scan_root_bus_bridge()`, and `pci_host_probe()`.
- Bus/device scan APIs include `pci_scan_child_bus()`, `pci_scan_bridge()`, `pci_scan_slot()`, `pci_scan_single_device()`, `pci_device_add()`, `pci_rescan_bus()`, and `pci_hp_add_bridge()`.
- Resource sizing helpers include `__pci_size_stdbars()`, `__pci_read_base()`, `pci_read_bases()`, and bridge-window readers for I/O, memory, and prefetchable memory.
- Device setup helpers include `pci_setup_device()`, `pci_cfg_space_size()`, `set_pcie_port_type()`, `pci_configure_device()`, and `pci_init_capabilities()`.

## Control Flow

Host bridge setup starts by allocating a `struct pci_host_bridge`, initializing default native-control flags, assigning bus operations and resource windows, registering the host bridge device, creating the root `struct pci_bus`, adding root resources, and placing the bus on `pci_root_buses`. `pci_scan_root_bus_bridge()` then scans children and tightens the bus-number resource when firmware did not provide one. `pci_host_probe()` wraps this in the rescan/remove lock, claims or assigns resources, configures PCIe bus settings for child buses, adds devices, and enables runtime PM for the host bridge device.

Device discovery reads vendor/device IDs with `pci_bus_read_dev_vendor_id()`, including Configuration RRS retry handling. `pci_scan_device()` allocates a `struct pci_dev`, fills IDs, and calls `pci_setup_device()`. Setup decodes header type, firmware nodes, class, config-space size, PCIe type, trust/removable state, INTx masking behavior, BARs, bridge windows, IRQs, subsystem IDs, and legacy IDE quirks. `pci_device_add()` then configures PCIe features, initializes the embedded `struct device`, applies fixups, initializes PCI capabilities, links the device to its bus list, selects an MSI domain, and registers it with the driver core.

Bridge scanning is two-pass. `pci_scan_child_bus_extend()` scans slots on the current bus, applies bus fixups once, counts hotplug and normal bridges, first scans firmware-configured bridges, then assigns bus numbers to bridges that need reconfiguration. `pci_scan_bridge_extend()` handles bridge bus-register validation, CardBus delegation, EA fixed bus numbers, subordinate bus updates, hotplug bus reservations, and runtime PM around config-space access.

## Dependencies

This file depends on nearly every PCI core subsystem: architecture `pcibios_*` hooks, ACPI and OF firmware helpers, MSI domains, IRQ domains, runtime PM, AER/DPC/RCEC/DOE/TPH/IDE capability initializers, SR-IOV, hotplug, resource assignment, DMA setup, and PCIe link/ASPM helpers. It also depends on standard kernel device model registration and locking.

## Integration Points

Host controller drivers enter through `pci_host_probe()` or lower-level root-bus creation APIs. Hotplug paths use `pci_hp_add_bridge()`, `pci_rescan_bus()`, and `pci_rescan_bus_bridge_resize()`. Capability modules integrate via `pci_init_capabilities()` and `pci_release_capabilities()`, including the RCEC code in `pcie/rcec.c` and TLP-related AER/DPC modules. Firmware integration happens through OF node assignment, ACPI fwnodes, MSI domain discovery, and resource-window parsing.

## Risks

Enumeration correctness depends on careful ordering: config-space size must be known before extended capability work, BAR sizing temporarily disables decode unless `mmio_always_on`, and bridge bus-number writes must avoid conflicts. The two-pass bridge scan has many firmware and hotplug corner cases, especially overlapping bus ranges, EA fixed bus numbers, and limited bus-number space. PCIe feature configuration may alter device behavior early, so quirks and host-bridge flags such as `no_ext_tags` and `preserve_config` are important safety valves. Runtime PM and asynchronous driver binding can expose ordering bugs if parent controller PM was not enabled before probing.

## Test and Build Signals

Build coverage comes from a kernel PCI build with representative options for PCIe, MSI, OF, ACPI, hotplug, SR-IOV, AER, DPC, and quirks. Runtime signals include `PCI host bridge to bus`, `root bus resource`, `BAR`, `PCI bridge to`, `busn_res`, link speed, and MPS/MRRS log messages. Strong tests exercise root-bus registration, empty slots, multifunction and ARI devices, malformed vendor IDs, bridge reconfiguration, hotplug bus growth, 64-bit BAR sizing, non-prefetch/prefetch bridge windows, and config-space alias fallback.
