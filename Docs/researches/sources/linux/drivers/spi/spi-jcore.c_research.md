# Research: sources/linux/drivers/spi/spi-jcore.c

## Purpose
J-Core SPI controller driver for simple byte-oriented SPI transfers. It controls chip select and baud rate through a combined control register and performs synchronous polling transfers.

## Important APIs/Data Structures
- `struct jcore_spi` stores SPI host, MMIO base, cached chip-select register bits, cached speed divider bits, requested speed, and reference clock frequency.
- Register interface is minimal: `CTRL_REG` and `DATA_REG`.
- SPI hooks: `transfer_one` and `set_cs`.
- `jcore_spi_wait()` polls the BUSY bit with a fixed loop limit.

## Control Flow
- `jcore_spi_probe()` allocates a host, configures three chip selects and supported modes, maps MMIO, reads optional `ref_clk` rate or defaults to 50 MHz, initializes CS high and 400 kHz speed, then registers the controller.
- `jcore_spi_chipsel()` updates the cached chip-select bit for the selected device and writes the control register.
- `jcore_spi_baudrate()` recalculates divider bits when transfer speed changes and reprograms the control register.
- `jcore_spi_txrx()` sets speed, loops over each byte, waits idle, writes TX data, starts transfer, waits idle again, reads RX if requested, finalizes the transfer, and returns `-EREMOTEIO` if it stopped early.

## Dependencies
- Depends on platform OF probing, SPI core, MMIO, optional clock framework, and polling delays.
- Compatible string is `jcore,spi2`.

## Integration Points
- Registers platform driver `jcore_spi` with platform alias.
- Exposes CPOL/CPHA/CS_HIGH, three chip selects, and bus number from platform device ID.
- The driver manually finalizes the transfer inside `transfer_one()`.

## Risks
- All transfers are byte-at-a-time and polling-based; throughput is limited.
- `transfer_one()` calls `spi_finalize_current_transfer()` before returning 0, which is a specific SPI core contract style that must be preserved.
- Timeout is a loop count, not time-based, so behavior varies with CPU speed.
- Clock lookup failure silently falls back to 50 MHz; wrong clock assumptions produce wrong SPI speeds.

## Test/Build Signals
- Build requires SPI, OF, platform device, MMIO, and optional clock framework.
- Probe tests should cover explicit `ref_clk`, missing clock fallback, MMIO resource failures, and three CS lines.
- Runtime tests should cover CPOL/CPHA/CS_HIGH, speed changes, TX-only/RX-only/full-duplex byte transfers, busy timeout, and transfer-finalization behavior.
