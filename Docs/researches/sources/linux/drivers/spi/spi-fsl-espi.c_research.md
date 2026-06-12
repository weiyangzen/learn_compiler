# Research: sources/linux/drivers/spi/spi-fsl-espi.c

## Purpose
`spi-fsl-espi.c` implements the enhanced Freescale eSPI controller used by MPC8536-style devices. It drives a FIFO-based controller, merges a SPI message into one hardware transaction, supports RXSKIP for command-then-read sequences, supports dual-output reads in that mode, and uses runtime PM.

## Important APIs/Data Structures
`struct fsl_espi` stores MMIO base, active transfer list pointers, TX/RX transfer pointers and positions, done flags, byte-swap flag, RXSKIP length, lock, input clock, and completion. `struct fsl_espi_cs` caches per-chip-select CSMODE settings. Register macros define global mode, event/mask, command, TX/RX FIFO, and per-CS mode fields.

## Control Flow
Probe allocates a SPI host, configures mode bits and word-size mask, gets system frequency, maps MMIO, requests IRQ, initializes registers and per-child CSMODE values, enables runtime PM, and registers the controller. Setup allocates per-device CS state, updates CPOL/CPHA/MSB/loop mode, computes speed divisors, and writes CSMODE. Message handling validates total length, stable bits-per-word/speed across transfers, and MSB word-size limitations. It then creates a synthetic transfer whose length is the full frame and whose delay is the maximum requested delay.

`fsl_espi_trans()` initializes TX/RX cursors, detects RXSKIP, optionally points RX at the second transfer, sets the CS mode, and starts `fsl_espi_bufs()`. That function programs SPCOM with chip select, length, RXSKIP, and dual-output flags, enables interrupts, fills TX FIFO, and waits up to two seconds. The ISR drains RX FIFO, refills TX FIFO, checks final DONE and FIFO counts, clears events, and completes.

## Dependencies
The driver depends on big-endian MMIO accessors, IRQs, OF resources, platform devices, `fsl_get_sys_freq()`, runtime PM, and the SPI core.

## Integration Points
OF match is `fsl,mpc8536-espi`. Device tree must provide `fsl,espi-num-chipselects`; child nodes may provide `fsl,csbef` and `fsl,csaft`. The SPI core uses `transfer_one_message`, not `transfer_one`, because the hardware transaction spans the whole message.

## Risks
All transfers in one message must share speed and bits per word. RXSKIP only supports a two-transfer write-then-read shape, and the skipped TX phase must fit in the 32-byte FIFO. Dual-output mode is rejected without RXSKIP. Timeout recovery only disables interrupts and reports `-ETIMEDOUT`; deeper hardware reset is not done in the transfer path. Byte-swapping for LSB-first word sizes above 8 must match the hardware FIFO access width.

## Test/Build Signals
Build requires Freescale SoC support for `fsl_get_sys_freq()`. Runtime checks include per-CS init logs, no `"Transfer timed out!"`, no final FIFO mismatch errors, and correct runtime PM suspend/resume. Tests should cover one- and multi-transfer messages, RXSKIP command/read, dual-output read, LSB-first 16-bit transfers, invalid mixed speed/word-size messages, and system suspend/resume.
