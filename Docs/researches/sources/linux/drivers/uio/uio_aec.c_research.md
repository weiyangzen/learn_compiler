# Research: sources/linux/drivers/uio/uio_aec.c

## Purpose
This file is a UIO PCI driver for Adrienne Electronics Corp VITC/LTC time-code devices. It exposes the board's I/O port region and interrupt events to userspace.

## Important APIs and Data Structures
The PCI ID table matches vendor `0xaecb` and device `0x6250`. `aectc_irq()` validates interrupt status via `INTA_DRVR_ADDR`, `INTA_ENABLED_FLAG`, and `INTA_FLAG`. Probe fills a `struct uio_info` with a port region, version, shared IRQ handler, and private `pci_iomap()` pointer.

## Control Flow
Probe allocates `uio_info`, enables the PCI device, requests regions, records BAR0 as `UIO_PORT_GPIO`, maps BAR0, registers the UIO device, enables interrupts, masks all interrupt sources, checks the enabled flag, and stores driver data. Interrupt handling reads status and mailbox to acknowledge board behavior before reporting `IRQ_HANDLED`. Remove disables interrupts, reads the mailbox to drop the IRQ, unregisters UIO, releases PCI regions, disables the device, and unmaps BAR0.

## Dependencies
The driver depends on PCI, I/O accessors, UIO core, shared IRQ support, and board-specific register layout.

## Integration Points
It registers a PCI driver named `aectc`. Userspace interacts through the UIO device and port metadata created by the core, while hardware interrupt enable/mask state is controlled directly in probe/remove and acknowledged through the mailbox read.

## Risks
Probe returns `-ENODEV` for several distinct failures, reducing diagnostic precision. Interrupt handling depends on reading `MAILBOX` as the acknowledgment side effect. The remove path disables interrupts before unregister, which is required because the UIO core frees IRQ during unregister.

## Test and Build Signals
Build requires `CONFIG_UIO_AEC`, PCI, and UIO core. Runtime signals include binding to the AEC PCI ID, `/dev/uioX` creation with port0 metadata, board-data log output, enabled interrupt flag after probe, and userspace receiving events for real board interrupts.
