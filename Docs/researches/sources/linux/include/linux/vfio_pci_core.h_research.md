# Research: sources/linux/include/linux/vfio_pci_core.h

## Purpose
Declares the shared VFIO PCI core interface used by PCI VFIO drivers. It provides region abstractions, PCI-specific device state, reset and interrupt tracking, BAR mmap helpers, migration hooks, and typed I/O access declarations.

## Important APIs/Data Structures
Important structures are `vfio_pci_eventfd`, `vfio_pci_regops`, `vfio_pci_region`, `vfio_pci_device_ops`, and `vfio_pci_core_device`. APIs initialize, release, register, unregister, enable, disable, mmap, match, request, setup BAR maps, query memory enablement, and perform aligned I/O reads/writes. Offset macros map VFIO region indexes into file offsets.

## Control Flow
A PCI VFIO variant embeds `vfio_pci_core_device`, initializes it through core helpers, registers it with VFIO, enables PCI resources on open, exposes BAR/config/vendor regions, handles interrupts and resets, and disables resources on close or unregister.

## Dependencies
Includes mutex, PCI, VFIO, irqbypass, RCU, types, UUID, and notifier headers. It depends on PCI core, VFIO core, eventfd/irqbypass, migration support, DMA-buf/P2P DMA integrations, and reset infrastructure.

## Integration Points
Used by the generic vfio-pci driver and vendor variants that reuse common PCI assignment behavior while adding device-specific regions or migration logic.

## Risks
BAR offset encoding and mmap alignment must be exact for userspace ABI. Interrupt and reset state is concurrency-sensitive across open, close, hot reset, and errors. Vendor regions need strict bounds and capability reporting. Device-specific ops must not bypass VFIO security guarantees.

## Test/Build Signals
Build signals are vfio-pci and variant driver builds. Runtime tests should cover region info, BAR mmap/read/write, MSI/MSI-X eventfds, reset paths, error handlers, migration regions, P2P/DMA-buf exposure, and hot-unplug.
