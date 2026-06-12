# Research: sources/linux/drivers/w1/masters/matrox_w1.c

## Purpose
This file implements a W1 master over Matrox G400 VGA DDC GPIO-style registers. It bit-bangs the 1-Wire data line through PCI MMIO registers.

## Important APIs/data structures
`struct matrox_device` stores mapped register pointers, data mask, physical/virtual MMIO addresses, and a dynamically adjacent `struct w1_bus_master`. Register macros define the Matrox base, status area, port index/data offsets, and DDC control/data registers. W1 callbacks are `matrox_w1_read_ddc_bit()` and `matrox_w1_write_ddc_bit()`.

## Control flow
PCI probe verifies the vendor/device id, allocates a combined device plus W1 master block, maps PCI resource 1, derives indexed register pointers, initializes DDC lines, fills W1 read/write bit callbacks, registers the W1 master, and stores driver data. Writes invert the logical 1-Wire output into the tristate-style DDC data control bit and clear the data register. Reads fetch the DDC data register. Remove unregisters the W1 master, unmaps MMIO, and frees memory.

## Dependencies
The driver depends on PCI core probing, Matrox PCI ids, MMIO byte accessors, barriers, and the W1 core. It relies on the G400 register layout described by constants in the file.

## Integration points
Kconfig symbol `W1_MASTER_MATROX` and the masters Makefile select this driver. The PCI id table binds it to `PCI_VENDOR_ID_MATROX` and `PCI_DEVICE_ID_MATROX_G400`; the W1 subsystem then performs higher-level timing around the bit callbacks.

## Risks
The driver maps a fixed 16 KiB region from resource 1 and assumes the G400 register layout. The read callback returns the raw data register rather than a masked boolean, so correctness relies on W1 core expectations or hardware values. Because it exposes only bit operations, timing and bus behavior are handled by generic W1 bit-banging paths.

## Test/build signals
Build with `CONFIG_W1_MASTER_MATROX` and PCI. Runtime signals include successful PCI probe on G400 hardware, MMIO mapping, W1 master registration, and 1-Wire slave discovery through DDC pins.
