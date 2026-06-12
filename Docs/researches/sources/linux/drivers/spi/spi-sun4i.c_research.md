# Research: sources/linux/drivers/spi/spi-sun4i.c

## Purpose
Implements the Allwinner Sun4i/Sun5i-style SPI host controller for `allwinner,sun4i-a10-spi`. It uses a 64-byte FIFO, interrupt-driven transfer completion/refill/drain, manual chip-select control, two clocks, and runtime PM.

## Important APIs/data structures
`struct sun4i_spi` stores the SPI controller, MMIO base, AHB/module clocks, completion, current TX/RX pointers, and remaining TX length. SPI hooks include `sun4i_spi_set_cs()`, `sun4i_spi_transfer_one()`, and `sun4i_spi_max_transfer_size()`. FIFO helpers drain RX FIFO, fill TX FIFO, read TX FIFO count, and enable/disable interrupt masks.

## Control flow
Probe allocates a host, maps registers, requests IRQ, fills controller capabilities, acquires `ahb` and `mod` clocks, initializes the completion, performs an initial runtime resume to enable clocks and set master/test mode, enables runtime PM, and registers the controller. Chip-select setup programs selected CS, manual CS mode, asserted level, and inactive polarity. Each transfer validates maximum size, initializes buffers, clears interrupts, resets FIFOs, programs CPOL/CPHA/LSB and discard-RX behavior, enables the controller, adjusts module clock if needed, selects divider mode CDR2 or CDR1, writes burst and transmit counts, fills FIFO to depth minus one, enables transfer-complete and RX FIFO interrupts plus TX refill if needed, starts exchange, and waits with a calculated timeout. The IRQ handler drains RX on complete or RX threshold, refills TX on TX threshold, disables TX threshold interrupt when no data remains, and completes the transfer on transfer-complete.

## Dependencies
Depends on SPI host APIs, platform/OF probing, common clocks, runtime PM, IRQs, completions, and MMIO byte/word accessors. It uses GPIO descriptors for chip-select integration and only supports 8-bit words.

## Integration points
Binds to `allwinner,sun4i-a10-spi`, registers four chip selects, advertises CPOL/CPHA/CS_HIGH/LSB_FIRST, and sets min/max speed plus maximum transfer size. SPI core runtime PM integration keeps clocks enabled only around active transfers.

## Risks
The timeout is derived from transfer length and speed with a minimum of 100 ms, but slow or heavily delayed hardware could still time out. Filling the FIFO completely is intentionally avoided due to known timeout behavior, so throughput is slightly constrained. TX-only transfers enable discard-RX behavior; RX correctness depends on draining thresholds and final drain at transfer complete. Transfers at or above the hardware maximum are rejected, with a stricter check for TX buffers to keep counter limits safe.

## Test/build signals
Build signals include SPI host, OF, clocks, IRQ, and runtime PM. Runtime validation should include RX, TX, and full-duplex transfers, FIFO refill/drain across more than 64 bytes, CPOL/CPHA/LSB modes, CS polarity, divider selection for low and high speeds, timeout handling, and runtime suspend/resume clock behavior.
