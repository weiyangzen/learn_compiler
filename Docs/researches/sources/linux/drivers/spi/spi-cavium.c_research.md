# Research: sources/linux/drivers/spi/spi-cavium.c

## Purpose
Implements the shared Cavium OCTEON/ThunderX SPI message transfer engine. Platform-specific files provide mapped registers and clock data; this file programs the MPI config, data, and transmit registers to execute byte-oriented SPI transfers.

## Important APIs/Data Structures
The core private state is `struct octeon_spi` from `spi-cavium.h`. `octeon_spi_transfer_one_message()` is the exported SPI controller callback. Internally, `octeon_spi_do_transfer()` performs one `spi_transfer`, and `octeon_spi_wait_ready()` polls the MPI status register.

## Control Flow
For each transfer in a message, the code derives CPHA, CPOL, CS polarity, LSB-first, three-wire, and `clkdiv` from the SPI device and transfer speed. It caches the last config register value to avoid redundant writes and enables the selected CS bit when the chip select is below four. Transfer data is chunked into at most nine bytes because the MPI data registers expose that limit. Each chunk writes data registers, programs the TX command with CS, transmit count, total count, and leave-CS policy, waits for the busy bit to clear, then copies received bytes back. Message status and actual length are set before `spi_finalize_current_message()`.

## Dependencies
Depends on the Linux SPI core, delays, MMIO `readq/writeq`, and MPI register unions/macros from `spi-cavium.h`.

## Integration Points
Called by both `spi-cavium-octeon.c` and `spi-cavium-thunderx.c` through `host->transfer_one_message`. It relies on those glue drivers to set `register_base`, register offsets, and `sys_freq`.

## Risks
`octeon_spi_wait_ready()` spins until hardware is not busy and has no timeout. Clock divisor calculation does not guard against invalid or zero `speed_hz`, so callers must rely on SPI core constraints. The `leavecs` logic depends on `cs_change` and last-transfer detection; mistakes here can deassert CS too early or leave it active.

## Test/Build Signals
Build as part of either Cavium OCTEON platform or ThunderX PCI driver. Runtime tests should cover messages with multiple transfers, `cs_change` combinations, RX-only/TX-only/full-duplex buffers, transfers longer than nine bytes, mode bit variations, and speed divisor behavior near the 16 MHz max.
