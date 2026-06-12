# Research: sources/linux/drivers/media/pci/smipcie/smipcie-main.c

## Purpose
This is the main SMI PCIe DVBSky/TechnoTrend driver. It handles PCI probe/remove, hardware mux/reset setup, bit-banged I2C buses, TS DMA ports, DVB adapter/demux/frontend registration, IRQ handling, and board-specific frontend/tuner attachment.

## Important APIs/data structures
- `smi_probe()` and `smi_remove()` are PCI lifecycle callbacks.
- `smi_hw_init()` configures port muxing, MPEG2 control, interrupt masking, and demod reset.
- `smi_i2c_init()` registers two `i2c-algo-bit` adapters.
- `smi_port_init()`, `smi_config_DMA()`, `smi_start_feed()`, and `smi_stop_feed()` allocate DMA buffers and control streaming.
- `smi_dma_xfer()` is the bottom-half worker that feeds completed DMA buffers to `dvb_dmx_swfilter_packets()`.
- `smi_fe_init()` dispatches to M88DS3103, M88RS6000, or SI2168/SI2157 attach paths.
- PCI ID entries map subsystem IDs to `struct smi_cfg_info` board layouts.

## Control flow
Probe enables PCI, allocates `smi_dev`, maps BAR0, sets 32-bit DMA, initializes hardware and I2C, attaches each configured TS port, initializes IR, optionally enables MSI, requests a shared IRQ, and starts IR. A TS port attach allocates one or two coherent DMA buffers, registers DVB adapter/demux/dmxdev/net, then attaches and registers the frontend. Starting a DVB feed configures DMA addresses/control registers, clears/enables interrupts, writes DMA management, and queues bottom-half work. IRQ handling dispatches TS port bits and IR bits. The worker validates DMA channel completion, computes byte count, feeds TS packets to demux, restarts DMA, and re-enables interrupts.

## Dependencies
The file depends on PCI, DMA mapping, workqueues, I2C algobit, DVB core, rc-core via IR hooks, and frontend/tuner headers for M88DS3103, TS2020, M88RS6000T, SI2168, and SI2157. It uses register and structure definitions from `smipcie.h`.

## Integration points
Kconfig and Makefile build this file with `smipcie-ir.c`. It registers a PCI driver for SMI vendor/device IDs and board-specific subvendor/subdevice pairs. DVB demux/network APIs expose transport streams to userspace; I2C adapters host demod/tuner clients; EEPROM reads populate proposed MAC addresses.

## Risks
`smi_start_feed()` and `smi_stop_feed()` update `port->users` without locking, so concurrent feed changes may race. `smi_add_i2c_client()` can call `i2c_client_has_driver()` on an error pointer from `i2c_new_client_device()` unless that API returns a non-error client in this kernel version. `smi_remove()` detaches TS ports before `smi_ir_exit()`, while probe error cleanup exits IR before ports; shared IRQ ordering should be watched. DMA worker runs immediately from start with `enable_and_queue_work()`, even before a real completion interrupt.

## Test/build signals
Build requires `CONFIG_DVB_SMIPCIE` and selected frontend/tuner drivers. Runtime success includes "card detected", DVB adapter/frontend registration, MAC logging, IRQ handling without length mismatch spam, and live TS data. Tests should cover single-port S950, dual-port S952/T9580/S2-4200, feed start/stop on both ports, IR events, remove while idle, and probe cleanup when a frontend module is missing.
