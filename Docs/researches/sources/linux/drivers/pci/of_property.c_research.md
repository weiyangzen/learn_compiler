# Research: sources/linux/drivers/pci/of_property.c

## Purpose

This file builds Open Firmware/device-tree properties for PCI devices and host bridges, mainly for dynamic OF node creation. It converts PCI resources, bus ranges, interrupt routing, compatibility strings, and register addresses into OF property encodings.

## Important APIs/Data Structures

- `struct of_pci_addr_pair` and `struct of_pci_range_entry` model OF PCI `reg` and `ranges` cells.
- `of_pci_set_address()` encodes PCI bus, device, function, register, address-space, prefetch, and relocatability fields.
- `of_pci_add_properties()` adds properties for a discovered PCI device or bridge node.
- `of_pci_add_host_bridge_properties()` adds root host-bridge properties.
- `of_pci_prop_intr_map()` synthesizes bridge `interrupt-map`, `interrupt-map-mask`, and `#interrupt-cells`.

## Control Flow

Property generation starts by distinguishing bridges from endpoints. Bridges get `device_type = "pci"`, `bus-range`, and an interrupt map for subordinate devices. Endpoints with interrupt pins get interrupt-controller metadata. Both kinds receive `ranges`, address and size cell counts, `reg`, `compatible`, and `interrupts` when present.

Resource conversion scans bridge windows or endpoint BARs, filters unsupported resource types, encodes parent and child addresses, and stores resource sizes in OF cells. Compatibility strings are generated as vendor/device, full class, and class-base entries. Host bridge range generation walks `bridge->windows` and emits PCI bus address to host address translations.

## Dependencies

The file depends on PCI resource helpers, OF changesets, OF IRQ parsing, bitfield macros, PCI interrupt swizzling, and internal PCI helpers. It assumes standard OF PCI address cell sizes of three address cells and two size cells.

## Integration Points

`of.c` calls these helpers while creating dynamic OF nodes for PCI devices and host bridges. The generated properties allow OF consumers to reason about devices discovered by PCI enumeration even when firmware did not provide static child nodes.

## Risks

OF PCI cell encoding is easy to corrupt because the first address cell mixes space, bus, device, function, register, and flags. Interrupt-map synthesis depends on successful parent-node lookup and correct swizzling for every subordinate child. Generated properties are attached through changesets, so apply/revert ordering must remain paired with dynamic node lifecycle.

## Test/Build Signals

- Build signal: compiled when OF and PCI dynamic-node support need property synthesis.
- Runtime signal: dynamic nodes contain valid `compatible`, `reg`, `ranges`, and interrupt properties.
- IRQ signal: `of_irq_parse_raw()` can resolve generated interrupt maps for subordinate functions.
- Resource signal: host bridge and endpoint properties reflect PCI resource windows and BAR sizes.
