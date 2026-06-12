# Research: sources/linux/drivers/spi/spi-bcm2835aux.c

## Purpose
This file implements the Broadcom BCM2835 auxiliary SPI controller driver. It is a simpler non-DMA controller driver that uses polling for short transfers, interrupts for longer transfers, GPIO-style chip-select expectations, debugfs counters, and platform registration for `brcm,bcm2835-aux-spi`.

## Important APIs/Data Structures
`struct bcm2835aux_spi` stores MMIO registers, clock, IRQ, cached CNTL0/CNTL1 register values, current TX/RX buffers and lengths, pending byte count, debugfs counters, and debugfs directory. SPI core callbacks include `bcm2835aux_spi_setup`, `prepare_message`, `unprepare_message`, `transfer_one`, and `handle_err`. Local helpers read/write registers, move packed 1-to-3-byte chunks through the FIFO, reset hardware, and perform common FIFO servicing.

## Control Flow
`bcm2835aux_spi_probe` allocates the host, sets mode and word-size capabilities, maps MMIO, enables the clock, gets the IRQ, validates clock rate, resets the hardware, requests the shared IRQ, registers the controller, and creates debugfs counters. `prepare_message` precomputes CNTL0/CNTL1 for enable, variable-width transfers, MSB-first direction, CPOL, and sample/launch edge. `transfer_one` calculates the speed field, sets buffers and pending count, estimates whether the transfer should finish within `polling_limit_us`, and chooses polling or interrupt mode. The IRQ handler services RX and TX FIFO levels, switches from TX-empty to idle interrupt when no TX bytes remain, and finalizes when RX length reaches zero.

## Dependencies
The file depends on Linux clock, completion, debugfs, interrupt, I/O, OF, platform, regmap include availability, SPI core, and spinlock headers. It uses only local register constants for the AUX SPI block and does not integrate with DMA.

## Integration Points
Device tree supplies the compatible string, MMIO resource, IRQ, clock, and preferably CS GPIOs. The SPI core supplies messages and manages GPIO chip selects; this driver intentionally warns that native chip select is unsupported except for limited legacy CS0 behavior. Debugfs exposes transfer mode counters for runtime observation.

## Risks
The driver uses variable-width FIFO words of up to three bytes, so `pending`, `tx_len`, and `rx_len` must stay synchronized or reads can be misaligned. Native CS support is explicitly limited: multiple CS lines, `SPI_CS_HIGH`, `cs_change`, and CS delays are not reliable without GPIO CS. CPHA is not advertised in `mode_bits`, so clients expecting all four SPI modes may be surprised. Polling fallback to interrupt mode must preserve enabled CNTL state and pending FIFO bytes.

## Test/Build Signals
Build signals include successful platform-driver compilation with debugfs optional stubs and no missing AUX register definitions. Runtime signals include probe with nonzero clock rate, warning-free operation when CS GPIOs are configured, correct polling/IRQ counter increments, successful fallback after polling timeout, and no stuck interrupt state after unprepare or error reset.
