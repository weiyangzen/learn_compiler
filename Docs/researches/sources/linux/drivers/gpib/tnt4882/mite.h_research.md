# Research: sources/linux/drivers/gpib/tnt4882/mite.h

## Purpose
This header defines data structures, helper declarations, inline accessors, and register/bit constants for the National Instruments MITE PCI interface helper used by the TNT4882 GPIB driver.

## Important APIs/data structures
- `PCI_VENDOR_ID_NATINST` identifies National Instruments PCI devices.
- `struct mite_dma_chain` describes a DMA chain entry with count, address, and next pointer.
- `struct mite_struct` records linked-list state, usage, referenced `pci_dev`, physical and mapped MITE/DAQ BAR addresses, a DMA near-end flag, and a fixed DMA ring.
- `mite_devices` is declared as the global list head.
- Inline helpers `mite_irq()` and `mite_device_id()` expose `pci_dev` IRQ and device ID.
- Function declarations cover MITE list setup/cleanup and per-device setup/unsetup.
- Register macros define DMA channel offsets, operation/control/status registers, transfer/count/link registers, FIFO range, address modes, and window-base registers/bits such as `MITE_IODWBSR` and `WENAB`.

## Control flow
The helper implementation allocates and fills `mite_struct` entries, while the TNT4882 driver reads IRQ/device IDs and mapped DAQ register addresses from those entries. Most DMA register constants are available for future or external DMA programming, although the listed TNT4882 code uses MITE primarily for PCI BAR mapping and IRQ/device metadata.

## Dependencies
- Includes Linux `pci.h` for `struct pci_dev`.
- Uses kernel bit macros through C files that include kernel headers.
- Consumed by both `mite.c` and `tnt4882_gpib.c`.

## Integration points
- The composite `tnt4882.o` links code that shares this header's `struct mite_struct` layout.
- `tnt4882_gpib.c` walks `mite_devices` and calls `mite_device_id()`/`mite_irq()` to bind supported PCI GPIB boards.
- `mite.c` fills `mite_io_addr` and `daq_io_addr`; `tnt4882_gpib.c` uses `daq_io_addr` as the controller MMIO base.

## Risks
- `extern inline` style can be sensitive to compiler/kernel inline semantics if included in multiple translation units.
- Many DMA constants are declared without corresponding implementation in the listed files, so they may be stale or untested.
- `MITE_RING_SIZE` embeds a large fixed ring array in every `mite_struct`, increasing allocation size even when DMA is unused.
- Header comments and constants come from broader DAQ/MITE support, not only GPIB.

## Test/build signals
- Header correctness is checked by compiling both `mite.c` and `tnt4882_gpib.c`.
- Linkage depends on a single definition of `mite_devices` from `mite.c`.
- Runtime validation should confirm `mite_irq()`/`mite_device_id()` match PCI enumeration and that `daq_io_addr` points to usable TNT4882 registers after `mite_setup()`.
