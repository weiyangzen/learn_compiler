# Research: sources/linux/samples/vfio-mdev/mtty.c

## Purpose
`mtty.c` is a sample mediated VFIO PCI serial-port device. It models one or two 16550-like UART ports behind PCI I/O BARs and demonstrates VFIO IRQ, migration, dirty-log, and mdev lifecycle hooks.

## Important APIs/data structures
`struct mdev_state` owns the embedded `vfio_device`, eventfd IRQ state, PCI config buffer, BAR metadata, UART port state, migration state, and migration files. `struct serial_port` models UART registers, divisor latch state, FIFO, overrun, and interrupt trigger level. `struct mtty_migration_file` wraps anonymous files used by VFIO migration. `mtty_types` publishes one-port and two-port mdev types.

## Control flow
Module init registers a char device, class, parent device, and mdev driver. Probe allocates a VFIO device; init reserves available ports atomically, initializes UART/config state, and enables migration ops. VFIO reads/writes decode the high-bit region index and dispatch config or BAR access. UART writes push bytes into loopback FIFO and raise INTx/MSI eventfds when enabled; reads expose RX, IIR, LSR, MSR, and divisor-latch behavior. Migration state changes create save/resume anonymous files, serialize `mtty_data`, and restore port state when moving from RESUMING to STOP.

## Dependencies
It uses VFIO/mdev, eventfd, anon inodes, PCI constants, serial register definitions, mutexes, atomics, wait-free file refcounting, and IOMMU emulation helpers.

## Integration points
VFIO userspace observes PCI device info, config and BAR regions, INTx/MSI IRQs, migration ops, and no-op log ops. Sysfs exposes mdev availability and a vendor sample attribute.

## Risks
This is intentionally simplified UART emulation. IRQ mode switching must be serialized by `ops_lock`; migration files can be disabled by reset/close; malformed migration input is rejected after header validation. The sample has limited BAR count and no real DMA.

## Test/build signals
Build as a kernel module with VFIO mdev support. Runtime signals include mdev type availability, port accounting, VFIO IRQ setup, loopback data behavior, and migration save/resume file transitions.
