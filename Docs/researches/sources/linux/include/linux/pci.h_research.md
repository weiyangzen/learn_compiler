# Research: sources/linux/include/linux/pci.h

## Purpose
Defines the main in-kernel PCI programming interface. The header exposes core PCI/PCIe data models, driver registration helpers, device discovery, config-space access, resource management, power management, reset, MSI/MSI-X IRQ allocation, error recovery, hotplug-facing helpers, SR-IOV hooks, PCIe capability helpers, fixup registration, VPD parsing, firmware-node integration, and logging wrappers.

## Important APIs/Data Structures
`struct pci_dev` is the central per-function object. It records bus topology, vendor/device/subsystem/class IDs, capability offsets, power and wake state, resources, IRQ/MSI state, error state, driver binding, hotplug and bridge flags, PCIe feature state, SR-IOV/ATS/PRI/PASID state when enabled, VPD state, reset-method priority, and optional feature state for AER, PTM, DPC, DOE, NPEM, IDE, TSM, and TPH.

`struct pci_bus` models a bus, including parent/child topology, devices, slots, bridge resources, bus-number resources, config ops, firmware/sysdata hooks, speed metadata, and bridge flags. `struct pci_host_bridge` models a root bridge and carries `struct pci_ops`, resource windows, DMA ranges, IRQ swizzling/mapping callbacks, firmware ownership flags for native PCIe services, optional domain and IDE stream state, and host-private storage.

`struct pci_ops` abstracts low-level config access through optional bus add/remove hooks plus `map_bus`, `read`, and `write`. `struct pci_driver` is the PCI bus driver contract, with ID table, probe/remove, suspend/resume/shutdown, SR-IOV callbacks, error handlers, sysfs groups, dynamic IDs, and DMA-management policy.

The header also defines `struct pci_slot`, `struct pci_vpd`, `struct pci_dynids`, `struct pci_error_handlers`, `struct msix_entry`, `struct pci_fixup`, `struct pcie_ptm_ops`, and `struct pci_ptm_debugfs`. Enumerations and flags cover resource indexes, INTx pins, power states, channel states, reset states, device/bus quirks, link widths, bus speeds, error-recovery results, global probe flags, PCIe bus tuning modes, fixup passes, and ASPM/PTM/IRQ bitmasks.

Key APIs include bus scanning (`pci_scan_root_bus`, `pci_host_probe`, `pci_scan_slot`, `pci_scan_bridge`), device lookup (`pci_get_device`, `pci_get_slot`, `pci_get_domain_bus_and_slot`, `pci_get_class`), config access (`pci_read_config_*`, `pci_bus_read_config_*`, `pcie_capability_*`), device enable/disable (`pci_enable_device`, `pcim_enable_device`, `pci_disable_device`), resource request and assignment (`pci_request_regions`, `pci_assign_resource`, `pci_bus_alloc_resource`), IRQ allocation (`pci_alloc_irq_vectors`, `pci_request_irq`, `pci_irq_vector`), power management (`pci_save_state`, `pci_set_power_state`, `pci_enable_wake`), resets (`pci_reset_function`, `pci_reset_bus`, `pcie_flr`), VPD helpers, SR-IOV helpers, ACS/DMA alias helpers, and registration macros (`pci_register_driver`, `module_pci_driver`, `DECLARE_PCI_FIXUP_*`).

## Control Flow
The normal driver path is: host/architecture code supplies a `pci_host_bridge` and `pci_ops`, the PCI core scans buses and creates `pci_bus`/`pci_dev` objects, fixups run at staged points, devices are added to the PCI bus type, and `pci_driver` instances registered through `pci_register_driver` match `struct pci_device_id` tables and receive `probe` callbacks. Removal and hotplug paths stop devices, remove buses, release resources, and call driver `remove`.

Config-space flow goes through raw or bus/device accessors. Bus-level access calls the active `pci_ops`, while device-level helpers use the device's bus/devfn. PCIe capability RMW helpers route selected concurrent registers through the locked variant and leave other positions unlocked.

Resource flow starts with firmware/root bridge windows, bus sizing and assignment, then driver requests for selected BARs. Mapping helpers expose BARs through `pci_ioremap_*`, `pci_mmap_resource_range`, and managed `pcim_iomap*` APIs. `pci_bus_for_each_resource` and `pci_dev_for_each_resource` wrap resource iteration.

Power and reset flow uses saved config state, PM capability state, wake/PME controls, D3cold policy, PCIe reset state, FLR, slot reset, and bus reset APIs. Error recovery flows through `struct pci_error_handlers`: error detection, optional MMIO re-enable, slot reset, reset prepare/done, resume, and correctable-error notification.

## Dependencies
The header includes generic kernel infrastructure for types, lists, resources, kobjects, devices, atomics, interrupts, I/O access, MSI APIs, resource extensions, and UAPI PCI definitions. It directly includes `linux/pci_ids.h` and later pulls in `asm/pci.h` and `linux/dma-mapping.h`. Many declarations depend on build options such as `CONFIG_PCI`, `CONFIG_PCI_MSI`, `CONFIG_PCI_IOV`, `CONFIG_PCIEASPM`, `CONFIG_PCIEPORTBUS`, `CONFIG_ACPI`, `CONFIG_OF`, `CONFIG_DEBUG_FS`, and numerous PCIe feature configs.

## Integration Points
This is the common contract between PCI core code, architecture-specific PCI code, firmware discovery code, hotplug drivers, endpoint and root-complex drivers, VFIO and SR-IOV users, MSI IRQ domains, power management, sysfs/procfs resource exposure, VPD users, PCIe port services, ASPM/PTM/AER/DPC features, IOMMU/DMA aliasing logic, and driver modules using `module_pci_driver`.

`pci_ids.h` supplies class/vendor/device constants used by ID-table macros and fixup declarations. `pci_hotplug.h` builds on `struct pci_slot`, `struct pci_bus`, and `struct pci_dev`. The PCS headers in this group are unrelated to PCI core except by naming proximity.

## Risks
`struct pci_dev` is broad and configuration-dependent, so layout and field availability differ across builds. Callers must respect capability presence, feature config stubs, and return values such as `-ENOSYS`, `-ENODEV`, or `PCIBIOS_FUNC_NOT_SUPPORTED`.

Config-space reads may legally return all ones, so `PCI_POSSIBLE_ERROR` is only a hint. PCIe capability RMW access requires the provided helpers for shared registers. Resource numbering is dense and includes standard BARs, ROM, optional SR-IOV BARs, and bridge windows; off-by-one BAR handling can target the wrong resource. Power, reset, hotplug, and error recovery flows interact with firmware ownership, bridge flags, and driver callbacks, so reset or D-state changes can break devices without the matching quirk flags.

## Test/Build Signals
Build coverage should include PCI-enabled and non-PCI configurations because the header provides many stubs under `!CONFIG_PCI`. Additional matrix points should cover MSI enabled/disabled, SR-IOV enabled/disabled, OF/ACPI firmware paths, PCIe port services, ASPM, PTM, and quirks. Functional signals include successful PCI driver registration/probe/remove, config-space access tests, BAR request/map/release paths, IRQ vector allocation fallback behavior, suspend/resume state save/restore, reset probing, VPD parsing, and hotplug rescan/remove locking.
