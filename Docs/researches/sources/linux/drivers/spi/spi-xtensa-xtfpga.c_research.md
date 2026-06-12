# Research: sources/linux/drivers/spi/spi-xtensa-xtfpga.c

## Purpose
This file implements a minimal SPI output driver for the Cadence/Xtensa XTFPGA SPI block. It uses `spi_bitbang` and supports transmit-only transfers by packing outgoing bits into 16-bit hardware writes.

## Important APIs/Data Structures
`struct xtfpga_spi` embeds `struct spi_bitbang`, stores the mapped register base, a shift accumulator, and the current accumulator bit count. Registers are limited to `XTFPGA_SPI_START`, `XTFPGA_SPI_BUSY`, and `XTFPGA_SPI_DATA`.

Important functions are `xtfpga_spi_txrx_word()` for bitbang word transmission, `xtfpga_spi_chipselect()` for accumulator boundary checks, `xtfpga_spi_wait_busy()` for bounded busy polling, and the platform probe/remove pair.

## Control Flow
Probe allocates a managed SPI host, marks the controller as no-RX, advertises 1 to 16 bits per word, uses the platform device ID as bus number, installs the bitbang chip-select and mode-0 TX/RX word callbacks, maps registers, clears START, verifies the device is not stuck busy, starts the bitbang controller, and stores the host in platform data.

Each bitbang word appends the outgoing value to an accumulator. Whenever at least 16 bits are available, the driver writes the top 16 bits to the DATA register, pulses START, waits for BUSY to clear with up to 100 one-microsecond waits, and clears START again. Chip-select transitions warn if a transfer ends with leftover bits in the accumulator and reset the accumulator size.

## Dependencies
The driver depends on platform devices, optional OF matching, MMIO raw read/write accessors, delays, SPI core, and `spi_bitbang`.

## Integration Points
It binds to platform alias `xtfpga_spi` and OF compatible `cdns,xtfpga-spi`. The SPI controller exposes no RX support, accepts only mode 0 through the installed bitbang callback, and supports bit widths from 1 to 16.

## Risks
The hardware path only emits a word when the accumulator reaches 16 bits; transfers whose total length is not a multiple of 16 bits trigger a warning and discard the partial accumulator on chip-select change. Busy waiting only warns on timeout and does not return an error to the SPI core. There is no explicit chip-select register programming, so chip-select handling is limited to accumulator state management. The driver uses raw MMIO accessors, which assumes the platform's native ordering is appropriate.

## Test/Build Signals
Build coverage needs Xtensa/platform, SPI bitbang, and OF support for device-tree systems. Runtime signals include probe rejecting devices stuck busy, successful `spi_bitbang_start()`, expected 16-bit DATA writes and START pulses on a logic analyzer, no leftover-bit warnings for aligned transfers, and clean `spi_bitbang_stop()` on remove.
