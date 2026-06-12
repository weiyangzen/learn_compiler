# Research: sources/linux/drivers/spi/spi-pic32-sqi.c

## Purpose

This file implements the Microchip PIC32 SQI controller as a DMA-descriptor-based SPI host. It targets serial quad interface transfers, supports single/dual/quad lanes in half-duplex mode, and builds hardware buffer-descriptor chains for each SPI message.

## Important APIs/data structures

- `struct buf_desc` mirrors the hardware buffer descriptor layout: control, status, DMA buffer address, and next descriptor pointer.
- `struct ring_desc` wraps each hardware descriptor with list membership, DMA address, and transfer length.
- `struct pic32_sqi` stores MMIO registers, clocks, SPI host, IRQ, completion, descriptor ring memory, free/used lists, current SPI device, cached speed, and cached mode.
- `pic32_sqi_one_transfer()` consumes a SPI transfer SG list and fills one or more descriptors with direction, lane width, CS, LSB-first, and hardware ownership bits.
- `pic32_sqi_one_message()` builds the descriptor list for the entire message, starts the hardware DMA engine, waits for packet completion, and finalizes the message.
- `ring_desc_ring_alloc()` allocates coherent descriptors and software ring wrappers.

## Control flow

Probe allocates a SPI host, maps registers, obtains the IRQ, enables `"reg_ck"` and `"spi_ck"` clocks, initializes completion and hardware state, allocates the descriptor ring, requests the IRQ, fills controller capabilities, and registers the SPI controller.

Hardware initialization performs a soft reset with local CPU interrupts masked because reset can trigger interrupts before handlers are ready. It disables SQI interrupts, configures FIFO thresholds, sets DMA mode, enables quad-lane data pins and burst mode, enables both chip selects, clears poll count, and resets cached speed/mode.

Message transfer starts by reinitializing completion and updating speed/mode when the SPI device changes. The driver does not support transfer-specific speed, bits-per-word, or delays. It walks all transfers, converts each RX or TX SG entry into a buffer descriptor, then marks the final descriptor with LAST, CS deassert, last-in-frame, and packet interrupt bits. It writes the first descriptor DMA address, enables interrupts, starts DMA descriptor processing, waits up to five seconds, stops DMA, disables interrupts, returns descriptors to the free list while accumulating actual length, and calls `spi_finalize_current_message()`.

Remove unregisters the controller, frees IRQ, releases descriptor memory, and drops the controller reference.

## Dependencies

The driver depends on platform MMIO/IRQ resources, clocks, coherent DMA allocation, SPI SG mappings supplied by the core, Linux list management, completions, and interrupt handling. It uses the SPI controller's DMA-related settings but owns the descriptor hardware directly rather than using the generic DMA engine API.

## Integration points

The controller registers `transfer_one_message`, hardware prepare/unprepare callbacks, `can_dma`, half-duplex flags, 2 chip selects, max DMA length 256 bytes per descriptor, 32-byte DMA alignment, 8-32 bits per word, and mode/lane capability flags. OF compatible `"microchip,pic32mzda-sqi"` binds the driver.

## Risks

The descriptor pool has a fixed 256-entry depth; if a message has more SG entries than available descriptors, `pic32_sqi_one_transfer()` breaks without returning an explicit error in the shown path. Transfer-specific speed/word/delay settings are not handled. Interrupt masking relies on sticky status bits and packet-complete behavior. Descriptor ownership and final descriptor flags are critical for CS deassertion and completion. There are source-level anomalies visible in this file around duplicated declarations in the descriptor helper area, which should be checked when building this subset.

## Test/build signals

Build signals include `module_platform_driver(pic32_sqi_driver)`, OF table metadata, and module metadata. Runtime signals include clock and IRQ acquisition failures, descriptor allocation failure logs, IRQ request failures, clock-stability polling in `pic32_sqi_set_clk_rate()`, five-second transfer timeout logging, DMA error interrupt handling, and SPI controller registration status.
