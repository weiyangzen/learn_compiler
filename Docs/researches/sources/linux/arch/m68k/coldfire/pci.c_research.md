# Research: sources/linux/arch/m68k/coldfire/pci.c

## Purpose
This file initializes PCI host-bus support for ColdFire processors with the 54xx-style PCI block. It sets up configuration-space access, memory and I/O windows, bus reset/arbitration, root-bus scanning, and IRQ mapping.

## Important APIs/Data Structures
- `mcf_mk_pcicar()`: builds a `PCICAR` config-space access descriptor.
- `mcf_pci_readconfig()` / `mcf_pci_writeconfig()`: `pci_ops` methods that temporarily map config space over the I/O window.
- `mcf_host_slot2sid[]` and `mcf_host_irq[]`: host-slot filtering and IRQ-routing tables for bus 0.
- `mcf_pci_mem`, `mcf_pci_io`, `busn_resource`: root-bus resource descriptors.
- `mcf_pci_map_irq()`: maps a discovered PCI slot to the platform IRQ.
- `mcf_pci_init()`: `subsys_initcall()` host-bridge initialization and bus scan.

## Control Flow
At subsystem-init time, `mcf_pci_init()` allocates a host bridge, resets the external PCI bus, reserves memory and I/O windows, configures the PCI arbiter and multifunction pins, programs initiator and target windows, maps the I/O/config aperture with `ioremap()`, releases reset after a 200 ms delay, and then scans the root bus through `pci_scan_root_bus_bridge()`. Config reads and writes are serialized implicitly by the `PCICAR` enable/disable sequence and access the appropriate byte/word/long from the mapped I/O aperture.

## Dependencies
The file depends on the generic PCI core, 54xx PCI register definitions from `<asm/m54xxpci.h>`, raw I/O helpers, and a fixed physical memory map for the initiator and target windows.

## Integration Points
This source is the architecture's PCI host-bridge glue. Any PCI child driver on supported ColdFire hardware depends on successful host-bus setup here. IRQ swizzling uses `pci_common_swizzle`, while final slot-to-IRQ mapping comes from `mcf_pci_map_irq()`.

## Risks
The implementation assumes only a small set of legal devices on bus 0 and filters the rest through `mcf_host_slot2sid[]`; wrong slot tables would silently hide devices. It also permanently maps the PCI I/O/config aperture and depends on very low-level bridge register sequencing, making it sensitive to hardware errata.

## Test/Build Signals
- Built when `CONFIG_PCI` is enabled for a ColdFire configuration that includes this file.
- Runtime signals include the initialization log messages, a successful `ioremap()` of the PCI aperture, discovered PCI devices, and working BAR/resource assignment.
- No local tests are present.
