# Research: sources/linux/drivers/spi/spi-mpc52xx-psc.c

## Purpose
`spi-mpc52xx-psc.c` drives Freescale MPC52xx Programmable Serial Controllers in SPI master mode. It uses the PSC receive FIFO alarm/RX-ready interrupt to coordinate chunked full-duplex transfers.

## Important APIs/data structures
- `struct mpc52xx_psc_spi` stores PSC/FIFO MMIO, IRQ, current bits-per-word, and completion.
- `struct mpc52xx_psc_spi_cs` stores per-device speed and bits-per-word.
- Main callbacks are setup/cleanup and `mpc52xx_psc_spi_transfer_one_message()`.
- `mpc52xx_psc_spi_transfer_rxtx()` sends and drains chunks using PSC/FIFO registers.

## Control flow
Probe allocates a host, sets mode bits, reads `cell-index` to set bus number, maps PSC and adjacent FIFO registers, requests IRQ, configures PSC clock/dividers and SPI mode, initializes completion, and registers the controller. Message transfer iterates transfers, applies speed/word overrides when present, activates CS state in PSC registers, calls the TX/RX routine, updates actual length, and delays. The TX/RX routine enables transmitter/receiver, sends chunks sized around FIFO limits, configures RX alarm or single-byte RX-ready interrupt, waits for completion, drains received bytes, and disables TX/RX at the end.

## Dependencies
The driver depends on platform/OF device properties, MPC52xx PSC definitions/helpers, IRQs, completions, PowerPC I/O helpers, and SPI core. Source-visible module wiring uses `module_platform_driver(mpc52xx_psc_spi_of_driver)` and `MODULE_DEVICE_TABLE(of, mpc52xx_psc_spi_of_match)`.

## Integration points
OF compatibles are `fsl,mpc5200-psc-spi` and legacy `mpc5200-psc-spi`. The host supports CPOL, CPHA, CS_HIGH, LSB_FIRST, and up to 255 chip-select values as encoded through PSC behavior.

## Risks
The driver uses a fixed `MCLK` of 20 MHz and an 8-bit CCR path, limiting speed accuracy. Chip-select deactivation is not explicit in the same way as GPIO-based drivers and depends on PSC EOF behavior. Waiting for completion has no visible timeout. Transfers with neither TX nor RX are rejected.

## Test/build signals
Source-level build signals include the platform-driver declaration, OF table export, PSC helper references, and module metadata. Runtime validation should cover valid `cell-index`, IRQ completion on RX-ready, multi-byte and single-byte transfers, mode/speed changes, and legacy compatible matching.
