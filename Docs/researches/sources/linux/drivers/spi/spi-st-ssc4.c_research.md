# Research: sources/linux/drivers/spi/spi-st-ssc4.c

## Purpose
Implements an STMicroelectronics SSC4-based SPI host controller using interrupt-driven FIFO transfers. It supports 8- and 16-bit words, GPIO chip selects, basic SPI modes, runtime PM, and SSC reset/configuration.

## Important APIs/data structures
`struct spi_st` holds the SSC MMIO base, clock, current TX/RX pointers, bytes-per-word, remaining words, baud rate, and transfer completion. SPI callbacks are `spi_st_setup()` and `spi_st_transfer_one()`. FIFO helpers `ssc_write_tx_fifo()` and `ssc_read_rx_fifo()` move up to the fixed eight-word FIFO size. `spi_st_irq()` advances each FIFO batch when the transmit shift register becomes empty.

## Control flow
Probe allocates a host, gets and enables the SSC clock, maps registers, disables I2C mode, resets SSC, briefly places the block in target mode before pin reconfiguration, requests the IRQ, enables runtime PM, and registers the controller. Device setup validates `max_speed_hz` and a valid GPIO chip select, computes the baud-rate generator, programs master mode, CPOL/CPHA, bit order, loopback, bits-per-word, FIFO enable bits, and clears the receive buffer. Transfers set TX/RX pointers and choose one-byte or two-byte buffer handling; even-length 8-bit transfers are optimized as half-length 16-bit SSC words. The transfer writes the initial FIFO, enables TX-empty interrupt, waits for completion, restores SSC control if it used the 16-bit optimization, finalizes the SPI transfer, and returns the byte count.

## Dependencies
Depends on SPI host and GPIO-descriptor APIs, platform/OF IRQ lookup, common clocks, completions, pinctrl PM states, runtime PM, and MMIO accessors. It uses the SPI core's GPIO chip-select handling rather than native hardware chip-select lines.

## Integration points
Binds to `st,comms-ssc4-spi` as platform driver `spi-st`. The controller advertises `SPI_CPOL`, `SPI_CPHA`, `SPI_LSB_FIRST`, `SPI_LOOP`, `SPI_CS_HIGH`, 8/16-bit words, GPIO descriptors, and `auto_runtime_pm`. PM callbacks gate the SSC clock and switch pinctrl states.

## Risks
`spi_st_transfer_one()` waits indefinitely on the completion; a missed TX-empty interrupt can hang the message pump. Even-length 8-bit transfers are repacked as 16-bit words, so byte ordering and FIFO reads must match hardware expectations. Setup requires a GPIO chip select and rejects devices without one. The transfer function returns `t->len` after calling `spi_finalize_current_transfer()`, which is the older convention and differs from drivers that return 0 for synchronous completion.

## Test/build signals
Build coverage requires SPI, OF, clocks, IRQ, pinctrl, and runtime PM. Runtime tests should include odd and even 8-bit lengths, 16-bit transfers, CPOL/CPHA/LSB/loopback modes, GPIO CS polarity, interrupt-driven FIFO refill/drain, and runtime/system suspend-resume.
