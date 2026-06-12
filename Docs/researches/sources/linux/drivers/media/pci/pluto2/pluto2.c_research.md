# Research: sources/linux/drivers/media/pci/pluto2/pluto2.c

## Purpose
This file implements the Pluto2 PCI DVB-T receiver driver. It handles PCI resource setup, MMIO register access, bit-banged I2C, frontend/tuner attachment, DMA interrupt processing, PID filtering, DVB demux/net registration, and card teardown.

## Important APIs/Data Structures
- `struct pluto` contains PCI, DVB, I2C, IRQ, and DMA state.
- `pluto2_probe()` and `pluto2_remove()` are PCI lifecycle entry points.
- `pluto_irq()` handles DMA completion and overflow interrupts.
- `pluto_start_feed()` and `pluto_stop_feed()` program hardware PID filters.
- `frontend_init()` attaches the TDA10046 frontend and local LG/Infineon tuner setup callback.

## Control Flow
Probe enables PCI, requests regions, maps BAR0, requests IRQ, initializes hardware/DMA, registers a bit-banged I2C bus, registers a DVB adapter/demux/dmxdev, attaches frontend/tuner, and initializes DVB networking. IRQs inspect `REG_TSCR`, process DMA-completed TS packets through `dvb_dmx_swfilter_packets()`, handle overflow/reset workarounds, and acknowledge the interrupt. Feed start/stop toggles per-PID registers or full-TS mode based on PID/index.

## Dependencies
The file depends on PCI, DMA mapping, interrupt handling, `i2c-algo-bit`, DVB core/demux/net APIs, and the TDA1004X frontend. Firmware requests for the frontend are routed through `pluto2_request_firmware()`.

## Integration Points
The PCI ID table matches SCM vendor/device IDs. The local Kconfig selects the TDA1004X frontend and bit-bang I2C support. Userspace receives data through DVB demux devices backed by the driver's DMA buffer and demux callbacks.

## Risks
The IRQ path includes workarounds for unreliable packet counters and repeated bogus interrupts, indicating fragile hardware behavior. `pluto_hw_init()` does not propagate `pluto_dma_map()` failure. The embedded DMA buffer is mapped with streaming DMA, so sync ordering is important. Feed user counters must remain balanced to avoid stuck full-TS or filtering state.

## Test/Build Signals
Runtime success logs board revision, serial number, and MAC address, then registers a frontend. Useful failure signals include "could not attach frontend", overflow IRQ logs, invalid packet counter reset logs, and "card has hung or been ejected".
