# Research: sources/linux/sound/soc/sprd/sprd-mcdt.c

## Purpose
`sprd-mcdt.c` implements the Spreadtrum Multi-Channel Data Transfer controller as a platform driver. It owns ten ADC and ten DAC FIFO channels, exposes a small exported channel API to other audio drivers, and programs MCDT registers for FIFO polling, FIFO interrupt, and DMA request modes.

## Important APIs/Data Structures
- `struct sprd_mcdt_dev` stores the device, MMIO base, spinlock, and fixed channel array.
- The global `sprd_mcdt_chan_list` plus `sprd_mcdt_list_mutex` tracks currently available channels for `sprd_mcdt_request_chan()` and `sprd_mcdt_free_chan()`.
- Exported APIs are `sprd_mcdt_chan_write()`, `sprd_mcdt_chan_read()`, `sprd_mcdt_chan_int_enable()`, `sprd_mcdt_chan_int_disable()`, `sprd_mcdt_chan_dma_enable()`, `sprd_mcdt_chan_dma_disable()`, `sprd_mcdt_request_chan()`, and `sprd_mcdt_free_chan()`.
- Register helper groups cover watermark programming, DMA channel and ACK selection, FIFO clear/status/address accounting, interrupt enable/clear/status, and AP interrupt mask routing.

## Control Flow
Probe maps the MCDT register resource, requests the single IRQ, initializes the spinlock, then calls `sprd_mcdt_init_chans()` to populate ADC and DAC channel descriptors with IDs, types, FIFO physical addresses, and list nodes. The IRQ handler walks all ADC channels for almost-full events and all DAC channels for almost-empty events, clears each interrupt, and invokes the registered callback under the controller spinlock.

Manual FIFO I/O rejects channels already in DMA mode, checks FIFO state and available bytes, then transfers 32-bit words directly through channel FIFO registers. Interrupt mode clears the FIFO, programs either ADC full or DAC empty watermarking, enables the matching interrupt, and records the callback. DMA mode is mutually exclusive with interrupt mode, clears the FIFO, programs watermarks, enables DMA, and binds the MCDT logical channel to one of five DMA request channels plus its ACK route.

## Dependencies
This file depends on Linux platform driver, MMIO, IRQ, mutex, spinlock, and module APIs. Its public types and prototypes come from `sprd-mcdt.h`. It assumes the device tree compatible `sprd,sc9860-mcdt` provides one register resource and one IRQ.

## Integration Points
Other Spreadtrum audio code can request an ADC or DAC MCDT channel, use its `fifo_phys` address for DMA slave configuration, and choose either interrupt-driven FIFO service or DMA-driven transfer. The exported symbols are the integration boundary; the platform driver itself does not register an ALSA component.

## Risks
The global channel list is not scoped per device, so multiple MCDT instances would share one pool. FIFO read/write sizes are treated as 32-bit word counts with no explicit check for non-word-aligned byte counts. The IRQ callback runs while holding the MCDT spinlock, so callback implementations must avoid sleeping and avoid re-entering APIs that need the same lock. `sprd_mcdt_remove()` deletes all entries from the global list, which would affect any other instance if present.

## Test/Build Signals
Build coverage comes from enabling `CONFIG_SND_SOC_SPRD_MCDT` and compiling the platform driver. Runtime signals include successful probe for `sprd,sc9860-mcdt`, IRQ registration, successful channel allocation/free cycles, MCDT FIFO interrupt callbacks, and DMA-mode playback/capture users that consume `fifo_phys`.
