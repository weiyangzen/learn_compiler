# Research: sources/linux/drivers/spi/spi-bcm2835.c

## Purpose
This file implements the main Broadcom BCM2835 SPI controller driver. It supports GPIO-based chip selects, polling, interrupt, and DMA transfer modes, debugfs transfer counters, DMA workarounds for TX-only/RX-only transfers, and platform-driver registration for `brcm,bcm2835-spi`.

## Important APIs/Data Structures
The private `struct bcm2835_spi` stores MMIO registers, clock, optional chip-select GPIO, IRQ, current transfer buffers and lengths, DMA prologue state, debugfs counters, DMA race flags, and reusable RX-only/TX-only DMA descriptors. `struct bcm2835_spidev` stores per-target prepared CS register values and a reusable DMA descriptor/address for clearing RX FIFO during TX-only transfers. SPI callbacks include `bcm2835_spi_setup`, `cleanup`, `prepare_message`, `transfer_one`, `handle_err`, and `max_transfer_size`.

## Control Flow
`bcm2835_spi_probe` allocates a controller, maps registers, enables the clock, initializes optional DMA channels and reusable descriptors, clears FIFOs, requests the shared IRQ, registers the SPI controller, and creates debugfs counters. Per-device setup allocates `struct bcm2835_spidev`, precomputes CPOL/CPHA CS values, prepares DMA clear descriptors, and converts native CS0/CS1 to GPIO descriptors when no DT GPIO was provided. Transfers compute the clock divisor, set 3-wire receive mode if needed, load TX/RX pointers, then choose polling for short transfers, DMA for sufficiently large transfers when channels exist, or interrupt mode otherwise. DMA transfers may run a CPU prologue to align first sglist entries, start TX early, set up RX late, and finalize from DMA callbacks.

## Dependencies
The file depends on Linux clock, completion, debugfs, DMA engine, DMA mapping, GPIO descriptor and lookup APIs, OF address helpers, interrupt handling, I/O accessors, overflow helpers, and the SPI core. It relies on BCM2835 SPI register layout and DREQ behavior encoded in local constants.

## Integration Points
Device tree supplies the compatible string, MMIO resource, IRQ, clock, DMA channels named `tx` and `rx`, and optionally CS GPIOs. The SPI core uses the driver for normal SPI transfers and `spi_map_buf`-produced scatterlists. Debugfs exposes polling/IRQ/DMA counters under a controller-specific directory. The GPIO workaround integrates with the BCM2835-family pinctrl GPIO controller for legacy native CS use.

## Risks
DMA mode has several hardware and DMA-engine constraints: FIFO accesses must be 4-byte chunks, DLEN is 16-bit, RX-only transfers overfill TX FIFO after completion, and TX-only transfers must keep clearing RX FIFO or transmission stalls. The prologue mutates DMA sglist addresses and lengths, so every error and completion path must call `bcm2835_spi_undo_prologue`. Polling falls back to IRQ mode after a time limit and must leave the FIFO state coherent. The native-CS-to-GPIO lookup path is marked as a workaround and can be fragile across pinctrl naming changes.

## Test/Build Signals
Build signals include successful compilation with DMA, GPIO, debugfs, and SPI core APIs, plus no warnings around cacheline alignment and scatterlist mutation. Runtime signals include correct transfer mode counters, reliable short polling transfers, interrupt fallback without hangs, DMA transfers across unaligned vmalloc-backed buffers, TX-only and RX-only DMA completion, no stale FIFO data after errors, and successful probe/remove/shutdown cleanup.
