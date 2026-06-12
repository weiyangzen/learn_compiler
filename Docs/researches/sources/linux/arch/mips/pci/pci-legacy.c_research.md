# Research: sources/linux/arch/mips/pci/pci-legacy.c

## Purpose
This file provides the older common MIPS PCI host-controller infrastructure used by many legacy platforms. It maintains the list of registered controllers, loads OF resource ranges, scans root buses, performs resource assignment or claiming, and supplies BIOS hooks such as resource alignment and device enablement.

## Important APIs/data structures
- Global `LIST_HEAD(controllers)`: registry of `struct pci_controller` instances.
- `register_pci_controller()`: central API for platform code to add a PCI host bridge.
- `pcibios_scanbus()`: allocates a `pci_host_bridge`, imports controller resources, scans the root bus, and performs assignment/claiming.
- `pci_load_of_ranges()`: OF parser that fills controller I/O and memory resources from DT ranges.
- `pcibios_align_resource()`, `pci_address_to_pio()`, `pcibios_enable_device()`: BIOS service hooks used by the core.

## Control flow
Platforms call `register_pci_controller()` after defining their `pci_controller`. That function requests the memory and I/O resources, appends the controller to the list, warns if `io_map_base` is unset, and immediately scans the bus if PCI initialization already ran. Earlier in boot, `pcibios_init()` iterates over all registered controllers and calls `pcibios_scanbus()`. The scan routine creates a host bridge, loads offset resources into its window list, sets swizzle/map callbacks, scans the root bus, tracks domain-numbering needs, then either claims firmware-assigned resources or sizes/assigns bridge resources before adding devices.

## Dependencies
- Linux PCI core facilities such as `pci_alloc_host_bridge()`, `pci_scan_root_bus_bridge()`, `pci_bus_assign_resources()`, and `pcie_bus_configure_settings()`.
- Generic resource trees `iomem_resource` and `ioport_resource`.
- Optional OF PCI range parsing support when `CONFIG_OF` is enabled.
- Platform-supplied `pcibios_map_irq` and controller-specific `pci_ops`.

## Integration points
- This is the main glue layer targeted by many `arch/mips/pci/*.c` platform files.
- Exposes `pci_load_of_ranges()` and `pcibios_get_phb_of_node()` to OF-based platform drivers.
- Respects `PCI_PROBE_ONLY` and platform `get_busno` callbacks, shaping how firmware-assigned buses/resources are preserved.

## Risks
- Resource registration failures silently skip bus scanning after only a warning, which can make bring-up failures look like absent hardware.
- Global mutable state (`controllers`, `pci_initialized`, static bus numbering state inside `pcibios_scanbus()`) assumes serialized initialization.
- `io_map_base` being unset is only warned about, so platforms may register partially configured controllers.
- Domain-number rollover handling is heuristic and reserves headroom to avoid 8-bit bus overflow, which may still surprise platforms with unusual topologies.

## Test/build signals
- Successful runtime registration prints warnings only on resource conflicts or missing `io_map_base`.
- Bus enumeration behavior differs depending on `PCI_PROBE_ONLY`; testing both firmware-configured and kernel-assigned cases is relevant for platforms using this path.
- OF-based platforms should show correctly loaded resource windows and a valid `of_node` on the host bridge.
