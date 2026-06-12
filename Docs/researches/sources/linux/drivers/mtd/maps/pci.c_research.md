# Research: sources/linux/drivers/mtd/maps/pci.c

## Purpose
`pci.c` is a generic MTD map driver for selected PCI flash devices, including Intel IQ80310 and DC21285 programming configurations.

## Important APIs/Data Structures
`struct mtd_pci_info` supplies board-specific init, exit, address-translate, and probe-name callbacks. `struct map_pci_info` embeds `map_info` and stores the mapped PCI base, device, and callbacks. Static map operations translate offsets before MMIO reads/writes.

## Control Flow
The PCI driver matches supported IDs, enables the device, requests regions, allocates a map, invokes board-specific init, probes the requested chip driver, and registers the MTD. Removal unregisters the MTD, destroys the map, calls board exit, frees the map, and releases PCI regions. IQ80310 init maps BAR0 and changes a window-base register; DC21285 init maps expansion ROM or BAR2 and may enable PCI ROM.

## Dependencies
The driver depends on PCI core, MTD map/chip probes, CFI for IQ80310, JEDEC for DC21285, and complex mapping support.

## Integration Points
It connects PCI resources and board-specific address translations to generic MTD chip drivers. `pci_set_drvdata()` stores the resulting MTD for remove.

## Risks
Board-specific init mutates PCI configuration and must restore it exactly. The generic failure path calls `map->exit()` only if `map` exists, so partial init behavior must tolerate uninitialized base state. Partitioning is not parsed; whole devices are registered.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_PCI`. Runtime success appears as PCI probe and MTD registration; failures include PCI enable/request errors, map allocation, board init failure, and missing chip probe.
