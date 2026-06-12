# Research: sources/linux/drivers/gpib/fmh_gpib/fmh_gpib.c

## Purpose
This file implements a GPIB driver for `fmh_gpib_core`, covering both platform-device hardware and a prototype PCI form. It wraps a CB7210/NEC7210-compatible core, optional DMA, and FIFO acceleration behind multiple common GPIB interface names.

## Important APIs/Data Structures
Registered interfaces include `fmh_gpib_unaccel`, `fmh_gpib`, `fmh_gpib_pci_unaccel`, and `fmh_gpib_pci`. Unaccelerated variants call NEC7210 read/write directly, platform accelerated variants use DMA, and PCI accelerated variants use FIFO register paths. `struct fmh_priv` stores embedded `nec7210_priv`, MMIO/fifo resources, IRQ, DMA channel, DMA buffer, FIFO base, burst length, and FIFO interrupt capability.

## Control Flow
Module init registers the platform driver, PCI driver, and four GPIB interfaces with rollback on failure. Attach for platform devices uses `driver_find_device` plus optional device-path matching, marks the matched device attached with drvdata, allocates private state, maps named `gpib_control_status` and `dma_fifos` resources, requests the IRQ, optionally acquires DMA channel `rxtx`, reads FIFO burst length, and initializes the core. PCI attach instead locates a prototype PCI device through `gpib_pci_get_device`, maps PCI BAR resources, requests shared IRQ, and initializes the same hardware core.

The interrupt path reads custom ISR/status/FIFO registers, pushes IFC events, delegates NEC7210 ISR handling, mirrors data-in/data-out/command-ready/RFD-holdoff/END state into NEC7210 state bits, handles FIFO half-empty/half-full interrupts, and wakes waiters. Accelerated DMA read/write paths configure slave DMA, arm FIFO counters/control bits, wait on DMA completion or bus/error conditions, then terminate DMA and copy staged data. FIFO read/write paths manually feed or drain half-FIFO chunks with EOI/END flags.

## Dependencies
The file depends on `fmh_gpib.h`, `gpibP.h`, NEC7210 helpers, Linux platform and OF matching, PCI, MMIO, DMAengine, DMA mapping, interrupts, delays, and kernel module infrastructure.

## Integration Points
The common GPIB layer selects one of the interface names and invokes the callbacks. Platform matching uses compatible string `fmhess,fmh_gpib_core` and device-path selection from common configuration. PCI matching uses placeholder Fluke vendor/device IDs declared in the header. Interrupts push common GPIB events and update wait conditions for common ioctl/read/write paths.

## Risks
Prototype PCI IDs are explicitly bogus placeholders. Attach error paths often return without full cleanup of resources already requested. The line-status function contains a duplicated `status |= BUS_NDAC;` statement. DMA mapping errors are logged but not always treated as fatal. Correct behavior depends on FIFO interrupt support for the accelerated PCI interface, and the code explicitly rejects that interface when support is absent.

## Test/Build Signals
Build should resolve platform, OF, PCI, DMAengine, NEC7210, and common GPIB symbols. Runtime validation should cover platform attach by device path, PCI attach with matching hardware, all four interface names, DMA reads/writes, FIFO reads/writes, RFD holdoff around END bytes, SRQ/IFC event propagation, and detach cleanup including DMA release, IRQ release, MMIO unmap, and region release.
