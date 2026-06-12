# Research: sources/linux/arch/powerpc/kernel/pci_32.c

## Purpose
This file is the 32-bit PowerPC PCI initialization frontend. It sets up 32-bit-specific globals, Open Firmware bus-number mapping support, PHB probing order, and the `pciconfig_iobase` syscall semantics for PPC32 systems.

## Important APIs/Data Structures
- Global state:
  - `isa_io_base`
  - `pci_dram_offset`
  - `pcibios_assign_bus_offset`
  - `pci_assign_all_buses`
  - `isa_bridge_pcidev`
- OF bus-map support:
  - `pci_to_OF_bus_map`
  - `pci_bus_count`
  - `make_one_node_map()`
  - `pcibios_make_OF_bus_map()`
  - `pci_create_OF_bus_map()`
- `pci_device_from_OF_node()`: converts an OF node to kernel PCI bus/devfn, with optional remapping through the OF bus map.
- `pcibios_setup_phb_io_space()`: adjusts PHB I/O resource coordinates after mapping.
- `pcibios_init()`: 32-bit PCI init sequence.
- `pci_bus_to_hose()` and `SYSCALL_DEFINE3(pciconfig_iobase, ...)`: per-bus physical base address query path.
- `fixup_cpc710_pci64()`: quirk that hides broken IBM CPC710 PCI64 BARs.

## Control Flow
- `pcibios_init()` prints the PCI probe banner, conditionally enables `/proc` domain display when bus numbers are domain-dependent, and decides whether to renumber all buses from `PCI_REASSIGN_ALL_BUS`.
- It iterates `hose_list`, optionally overwriting each `hose->first_busno`, sets `last_busno = 0xff`, scans the PHB via `pcibios_scan_phb()`, then immediately adds discovered devices with `pci_bus_add_devices()`.
- If buses were renumbered, it updates `next_busno` to keep future PHBs disjoint.
- On OF-based pmac/chrp systems with bus-map support, it computes `pci_bus_count` and populates the `pci-OF-bus-map` property when bus renumbering happened.
- It then delegates resource handling to `pcibios_resource_survey()`, followed by platform hooks `ppc_md.pcibios_fixup()` and `ppc_md.pcibios_after_init()`.
- `pci_device_from_OF_node()` parses `reg` to get OF bus/devfn, then optionally walks all PCI devices to map back from OF bus numbers to kernel-assigned bus numbers.
- `pciconfig_iobase` resolves the PHB by bus number and returns the first bus number, MMIO offset, I/O base physical address, or ISA bases depending on `which`.

## Dependencies
- Common PCI backend from `pci-common.c`: `hose_list`, `pcibios_scan_phb()`, `pcibios_resource_survey()`, `pcibios_io_space_offset()`.
- OF services: `of_get_property()`, `of_find_node_by_path()`, `of_add_property()`.
- Generic PCI core iteration helpers: `pci_get_domain_bus_and_slot()`, `for_each_pci_dev()`, `pci_bus_add_devices()`.
- Platform hooks in `ppc_md`.

## Integration Points
- Drives the common PHB scanner for PPC32 systems.
- Exposes OF bus translation used by pmac-specific code paths and by anything mapping device tree handles to kernel PCI identifiers.
- Publishes a `pci-OF-bus-map` property so user-visible `/proc` device tree consumers can see firmware-to-kernel bus renumbering.

## Risks
- The OF bus-map logic depends on bridge `class-code`, `reg`, and subordinate bus discovery; incorrect firmware properties will break reverse mapping.
- `pciconfig_iobase` returns physical addresses/offsets based on hose lookup by bus number, so bus renumbering errors directly affect user-space consumers.
- `fixup_cpc710_pci64()` intentionally hides BARs, which is correct for that part but would be dangerous if applied too broadly.

## Test/Build Signals
- Build signals: `subsys_initcall(pcibios_init)`, exported globals/symbols, and a header fixup quirk registration.
- Runtime signals:
  - boot logs showing PHB scan order and any bus renumbering side effects
  - pmac/chrp systems with `CONFIG_PPC_PCI_OF_BUS_MAP` should expose `/proc/device-tree/pci-OF-bus-map`
  - `pciconfig_iobase` callers on 32-bit user space should receive stable bridge/I/O base values.
