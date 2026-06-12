# Research: sources/linux/drivers/pci/setup-cardbus.c

## Purpose
This file handles CardBus bridge bus-number scanning plus I/O and memory window sizing/programming. It preserves legacy CardBus behavior such as fixed reserve sizes, secondary latency timer programming, and kernel-parameter overrides.

## Important APIs and Data Structures
- `pci_cardbus_resource_alignment()` returns CardBus-specific alignment for I/O and memory windows.
- `pci_bus_size_cardbus_bridge()` initializes CardBus bridge resource windows and optional realloc requests.
- `pci_setup_cardbus_bridge()` writes bridge I/O and memory base/limit registers from assigned bus resources.
- `pci_setup_cardbus()` parses `pci=cbiosize=` and `pci=cbmemsize=` options.
- `pci_cardbus_scan_bridge_extend()` creates or reuses a subordinate bus and reserves extra bus numbers for inserted cards.

## Control Flow
Sizing first allocates two I/O windows, then checks/modifies the CardBus bridge control register so MEM1 is non-prefetchable and MEM0 reports prefetch support when possible. Depending on prefetch support, it sizes one prefetchable and one non-prefetchable memory window, or one larger non-prefetchable window.

Bridge setup converts resources to bus addresses and writes `PCI_CB_IO_*` and `PCI_CB_MEMORY_*` base/limit registers when resources are assigned. Bus scanning runs in two passes: pass zero disables config forwarding, pass one clears errors, finds fixed bus numbers from EA if available, adds/reuses the child bus, writes primary/secondary/subordinate numbers in one dword, reserves up to three extra bus numbers, then validates the subordinate range.

## Dependencies
It depends on PCI config accessors, resource flags, `pci_dev_res_add_to_list()`, EA fixed bus-number helpers, bus creation/update helpers, and local constants in PCI headers. It is called from `setup-bus.c` and PCI bus scanning code.

## Integration Points
`setup-bus.c` delegates CardBus sizing and programming here. Enumeration code uses `pci_cardbus_scan_bridge_extend()` when scanning CardBus headers. Kernel command-line PCI option parsing routes CardBus size options to `pci_setup_cardbus()`.

## Risks
CardBus support relies on legacy register semantics and bridge control bits; changing window selection may break old yenta/CardBus assumptions. Bus-number reservation must avoid collisions during hotplug rescans. Optional realloc records alter resource `end` values temporarily and depend on later allocator restoration.

## Test/Build Signals
Builds with PCI/CardBus-capable configurations. Runtime signals include boot messages for CardBus bridge windows, correct `PCI CardBus dddd:bb` child bus names, working bus-number reservation for cards containing PCI-to-PCI bridges, and successful command-line overrides for `cbiosize`/`cbmemsize`.
