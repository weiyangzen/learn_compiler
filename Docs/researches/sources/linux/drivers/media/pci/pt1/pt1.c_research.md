# Research: sources/linux/drivers/media/pci/pt1/pt1.c

## Purpose
This file implements the Earthsoft PT1/PT2 PCI DVB driver. It initializes PCI/MMIO hardware, implements a custom I2C sequencer, attaches four demod/tuner frontend pairs, manages power/reset/LNB state, builds DMA table rings, polls captured unit packets in a kernel thread, reconstructs MPEG TS packets, and feeds DVB demuxes.

## Important APIs/Data Structures
- `struct pt1` stores PCI registers, I2C adapter, four frontend adapters, DMA tables, polling thread state, power/reset state, and frontend clock.
- `struct pt1_adapter` stores per-frontend demux, frontend, I2C clients, TS reconstruction buffer, counters, and wrapped frontend callbacks.
- `pt1_probe()` and `pt1_remove()` are PCI lifecycle entry points.
- `pt1_i2c_xfer()` implements the custom hardware I2C algorithm.
- `pt1_thread()` polls DMA table pages and calls `pt1_filter()` to reconstruct TS packets.

## Control Flow
Probe enables PCI, maps BAR0, allocates four DVB adapters/demux devices, registers the I2C adapter, initializes the card sequencer, resets PCI/RAM, powers the board, attaches frontends, and registers DMA tables. The first demux feed starts the polling thread and enables that stream. The thread walks the current table/buffer, filters completed upackets into 188-byte TS packets, advances table counters, and sleeps briefly when no page is ready. Frontend init/sleep/voltage callbacks are wrapped to update shared power bits and reconfigure demods on wake.

## Dependencies
The file depends on PCI, coherent DMA, vmalloc, kthreads/freezer, I2C, DVB demux/adapter/frontend APIs, and subdrivers `tc90522`, `qm1d1b0004`, and `dvb_pll`.

## Integration Points
Kconfig/Makefile build it as `earth-pt1`. PCI IDs cover devices `0x10ee:0x211a` and `0x10ee:0x222a`; the device ID selects 20 MHz or 25 MHz frontend configuration tables. DVB userspace interacts with four registered adapters and demuxes.

## Risks
The custom I2C implementation does not support pure reads or reads longer than four bytes. DMA polling depends on sentinel fields and table count synchronization rather than interrupts. Power bit handling includes a comment noting sleep bits should depend on adapter sleep state but currently always sets static bits. Resume returns success even after internal resume failure.

## Test/Build Signals
Runtime signals include successful sync/unlock/reset logs by absence of errors, frontend registration for four adapters, and demux output. Failure signals include "could not sync/unlock/reset", "failed to init FE", ratelimited device buffer overflow, and data loss messages.
