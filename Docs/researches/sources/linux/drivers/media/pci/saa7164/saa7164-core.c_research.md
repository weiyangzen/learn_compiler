# Research: sources/linux/drivers/media/pci/saa7164/saa7164-core.c

## Purpose
This file is the main PCI driver and runtime coordinator for NXP SAA7164 media bridge cards. It owns module parameters, board detection, PCI/MMIO setup, firmware boot sequencing entry points, command interrupt dispatch, DVB/encoder/VBI port registration, debugfs reporting, and device teardown.

## Important APIs/data structures
- `saa7164_initdev()` and `saa7164_finidev()` are the PCI probe/remove callbacks.
- `saa7164_dev_setup()` allocates device identity, board selection, I2C bus state, port state, MMIO mappings, and interrupt register offsets.
- `saa7164_port_init()` classifies TS, encoder, and VBI ports and initializes DMA queues, wait queues, work items, locks, and histograms.
- `saa7164_irq()` reads four interrupt-status words, maps interrupt IDs to command, TS, encoder, or VBI handlers, then acknowledges handled bits.
- `saa7164_work_enchandler()` and `saa7164_work_vbihandler()` drain completed hardware buffers into user-facing buffers after deferred IRQ processing.
- Global module parameters include `debug`, `fw_debug`, `encoder_buffers`, `vbi_buffers`, `waitsecs`, `card`, `crc_checking`, `guard_checking`, and `enable_msi`.

## Control flow
Module init registers `saa7164_pci_driver` and debugfs. Probe registers a V4L2 device, enables PCI, maps BAR0/BAR2, requests MSI or shared IRQ, initializes command slots, downloads firmware for known boards, reads firmware descriptors, sets up the command bus and I2C adapters, runs board setup, enumerates firmware subdevices, and conditionally registers DVB TS, MPEG encoder, and VBI devices per board port layout. Runtime TS IRQs synchronously pass buffers to `dvb_dmx_swfilter_packets()`, while encoder/VBI IRQs schedule work that copies completed DMA buffers to software read queues and wakes readers. Remove stops optional firmware debug thread, unregisters feature devices, unregisters I2C, frees IRQ/MSI, disables PCI, removes the device from `saa7164_devlist`, unregisters V4L2, and frees memory.

## Dependencies
The file depends on Linux PCI, IRQ, workqueue, debugfs, kthread/freezer, V4L2, DVB demux, firmware status registers, and internal helpers declared in `saa7164.h`. It calls into `saa7164-fw.c`, `saa7164-bus.c`, `saa7164-cmd.c`, `saa7164-api.c`, `saa7164-cards.c`, `saa7164-i2c.c`, `saa7164-dvb.c`, `saa7164-encoder.c`, `saa7164-vbi.c`, and buffer helpers.

## Integration points
Probe/remove integrate with the PCI core. `v4l2_device_register()` anchors V4L2 child nodes. DVB TS ports feed the kernel demux. Encoder and VBI devices expose read/poll V4L2 file operations in their own files. Firmware command responses are bridged through `saa7164_irq_dequeue()` via `dev->workcmd`. Debugfs exposes command ring snapshots for all devices on `saa7164_devlist`.

## Risks
Several paths intentionally continue after failures, notably firmware bus setup and feature registration, so partial devices can exist. `BUG_ON()` is used in TS IRQ handling and port setup, making malformed firmware descriptors or unexpected buffer counters fatal. Encoder/VBI deferred code assumes an eight-buffer modulo in places even though `hwcfg.buffercount` is consulted elsewhere. Guard and CRC checks are diagnostic but add overhead. `saa7164_initdev()` returns success after firmware failure through `fail_fw`, leaving a PCI device registered without features.

## Test/build signals
Build coverage requires `CONFIG_VIDEO_SAA7164` and its DVB/V4L2 dependencies. Runtime signals include probe logs with subsystem and board name, firmware version/status logs, "Bus is operating correctly", registered `videoN`/`vbiN`/DVB adapter messages, IRQ/dma histograms, and debugfs `saa7164` output. Useful negative signals are firmware download errors, "Failed to communicate with the firmware", unhandled interrupt logs, guard buffer breach reports, and DVB/encoder/VBI registration failures.
