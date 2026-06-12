# Research: sources/linux/drivers/uio/uio_cif.c

## Purpose
This file is a UIO PCI driver for Hilscher CIF cards based on the PLX9030 bridge. It exposes device memory BARs and provides an interrupt handler that disables board interrupts for userspace acknowledgment.

## Important APIs and Data Structures
The PCI ID table matches PLX9030 devices with PEP subvendor and Profibus or DeviceNet subdevice IDs. `hilscher_handler()` checks the PLX `INTCSR` register for interrupt enabled and active bits. Probe fills `struct uio_info` with two physical memory maps, IRQ metadata, version, and a subdevice-specific name.

## Control Flow
Probe allocates UIO info, enables the PCI device, requests regions, maps BAR0 internally for interrupt control, exposes BAR0 and BAR2 as `UIO_MEM_PHYS`, chooses a name from the subdevice ID, registers the UIO device, and stores driver data. On interrupt, the handler verifies active INT1, clears the enable bit to stop further interrupts, and returns `IRQ_HANDLED`. Remove unregisters UIO, releases regions, disables PCI, and unmaps BAR0.

## Dependencies
The file depends on PCI, PLX bridge IDs, UIO core, I/O memory mapping, and shared IRQ support.

## Integration Points
It registers PCI driver `hilscher`. UIO core creates `/dev/uioX` plus `maps/map0` and `maps/map1`, while userspace is responsible for device-level interrupt acknowledgment and re-enabling as appropriate.

## Risks
Only BAR0 is internally mapped; BAR2 is exposed but not kernel-mapped. The handler disables INT1 but does not provide an `irqcontrol` callback, so re-enable policy depends on userspace manipulating device registers through mmap. As with many simple UIO PCI drivers, hardware-specific safety is pushed to userspace.

## Test and Build Signals
Build requires `CONFIG_UIO_CIF`, PCI, and UIO core. Runtime signals include successful binding to known subdevice IDs, two sysfs memory maps, interrupt events when INT1 is enabled and active, and no shared-IRQ false positives when status bits are clear.
