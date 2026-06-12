# Research: sources/linux/drivers/pci/rom.c

## Purpose

`rom.c` implements PCI option ROM access helpers. It enables and disables ROM BAR decoding, maps the ROM window into kernel virtual address space, determines the actual ROM image size inside the possibly larger PCI resource window, and unmaps/restores decode state.

The file also handles shadow ROM resources, where the ROM content is already available from a RAM shadow copy and hardware ROM decoding does not need to be toggled.

## Important APIs/Data Structures

- `pci_enable_rom(struct pci_dev *pdev)`: enables ROM decoding by programming `pdev->rom_base_reg` with the resource bus address and `PCI_ROM_ADDRESS_ENABLE`.
- `pci_disable_rom(struct pci_dev *pdev)`: clears `PCI_ROM_ADDRESS_ENABLE` unless the resource is a shadow ROM.
- `pci_map_rom(struct pci_dev *pdev, size_t *size)`: assigns the ROM resource if needed, enables ROM decode, maps it with `ioremap()`, computes true image size, and returns an `__iomem` pointer.
- `pci_unmap_rom(struct pci_dev *pdev, void __iomem *rom)`: unmaps with `iounmap()` and disables ROM decode unless the resource was already enabled.
- `pci_get_rom_size(struct pci_dev *pdev, void __iomem *rom, size_t size)`: private parser that walks PCI ROM images using the `0xAA55` header signature, the PCI data structure pointer at offset 24, the `PCIR` signature, image length in 512-byte units, and the last-image bit.

Important data structures are `struct pci_dev`, `struct resource`, `struct pci_bus_region`, and the ROM resource slot `pdev->resource[PCI_ROM_RESOURCE]`.

## Control Flow

`pci_map_rom()` is the main high-level entry point. If the ROM resource has no parent, it first tries `pci_assign_resource()`. It then reads the resource start and length, rejects a zero-length window, and calls `pci_enable_rom()`. The enable path returns early for missing resources or shadow ROMs; otherwise it converts the resource to a bus address, preserves unrelated ROM BAR bits, sets the address and enable bit, and writes the ROM BAR.

After enabling, `pci_map_rom()` calls `ioremap()` and then `pci_get_rom_size()` to avoid exposing a window size larger than the actual option ROM image. The parser advances image by image until it sees an invalid signature, a zero length, the last-image bit, or the end of the resource window. It clamps the returned size to the PCI window size to tolerate broken ROM length fields.

On invalid images or mapping failure, `pci_map_rom()` unmaps as needed and restores decode state only if the resource did not originally have `IORESOURCE_ROM_ENABLE`. `pci_unmap_rom()` follows the same restore rule after `iounmap()`.

## Dependencies

The file depends on PCI resource/config helpers from `<linux/pci.h>` and `"pci.h"`, kernel I/O mapping APIs, slab/kernel headers, `pcibios_resource_to_bus()`, `pci_assign_resource()`, `pci_resource_start()`, `pci_resource_len()`, and MMIO accessors such as `readb()`, `readw()`, and `readl()`.

ROM behavior depends on resource flags: `IORESOURCE_ROM_SHADOW` avoids hardware decode changes, and `IORESOURCE_ROM_ENABLE` records whether ROM decoding should remain enabled after map/unmap failure or cleanup.

## Integration Points

These helpers are exported for PCI drivers and subsystems that need to inspect or copy option ROM contents. They integrate with PCI resource assignment because an unassigned ROM BAR can be assigned on demand. They integrate with platform address translation through `pcibios_resource_to_bus()` and with generic MMIO mapping through `ioremap()` and `iounmap()`.

The enable/disable helpers directly affect device address decoding, so callers must coordinate with device state and driver access to normal MMIO BARs.

## Risks

Enabling ROM decoding can disable or conflict with other device decoders on hardware that shares address decode between ROM and MMIO resources. Mapping a malformed ROM can produce invalid signatures or bad length fields, so `pci_get_rom_size()` validates headers and clamps to the resource window.

State restoration is subtle: if `IORESOURCE_ROM_ENABLE` was not set, error paths and unmap disable decoding again; if it was set, decoding is left enabled. Incorrect resource assignment or bus-address conversion would program the wrong ROM BAR address.

## Test/Build Signals

Build signals are clean PCI builds with ROM access helpers exported. Runtime signals include successful non-NULL `pci_map_rom()` with a nonzero true size for valid ROMs, `pci_info()` messages for invalid ROM or data signatures, correct behavior for shadow ROMs without config-space writes, and decode state restored after `pci_unmap_rom()` or map failure.

Useful validation includes devices with valid multi-image ROMs, devices with oversized ROM windows, invalid or truncated ROM contents, unassigned ROM resources that require assignment, and devices where ROM decode was already enabled before mapping.
