# Research: sources/linux/drivers/spi/spi-ar934x.c

## Purpose
`spi-ar934x.c` drives the SPI controller found in Qualcomm Atheros AR934x/QCA95xx SoCs. It exposes a compact polling-based SPI host that manually chunks transfers through 32-bit data registers and a shift-control register.

## Important APIs and Data Structures
- `struct ar934x_spi` stores the SPI controller pointer, register base, clock, and cached clock frequency.
- `ar934x_spi_clk_div()` computes the hardware clock divider from the input clock and requested SPI speed.
- `ar934x_spi_setup()` clamps or rejects device max speed against hardware divider limits.
- `ar934x_spi_transfer_one_message()` is the main transfer engine and finalizes each SPI message itself.

## Control Flow
Probe maps the controller, enables the clock, allocates a SPI host, switches the hardware from flash mapping into SPI controller register mode, initializes default pin state, fills controller callbacks, and registers the host.

During setup, zero or over-high `max_speed_hz` is clamped to half the controller clock, while speeds below the 6-bit divider range are rejected. During message transfer, each `spi_transfer` selects a byte width from `bits_per_word`, programs the divider, clears `DATAOUT`, and then iterates over the buffer in chunks up to the selected word width. TX bytes are packed MSB-first into a 32-bit register, the shift command asserts the selected chip-select and bit count, and `readl_poll_timeout()` waits up to 5 usec for `SHIFT_EN` to clear. RX bytes are unpacked from `DATAIN` in reverse order, then word and transfer delays are honored.

## Dependencies
- SPI core message API, including `spi_finalize_current_message()`, `spi_delay_exec()`, and `spi_transfer_delay_exec()`.
- Clock framework for the peripheral clock.
- MMIO and `readl_poll_timeout()` from `linux/iopoll.h`.
- OF/platform binding with compatible `qca,ar934x-spi`.

## Integration Points
- Built through `CONFIG_SPI_AR934X` as `spi-ar934x.o`.
- Controller supports three native chip-selects, `SPI_LSB_FIRST` mode bit, and 8/16/24/32 bits-per-word masks.
- The driver sets `transfer_one_message` rather than `transfer_one`, so it owns per-message iteration and finalization.

## Risks
- Timeout is fixed at only 5 usec per chunk; slow or wedged hardware returns a generic `-EIO` at message level.
- `term` becomes set for the final chunk of the final transfer and is not reset inside later loop iterations, though there are no later chunks after it is set for the last transfer.
- `SPI_LSB_FIRST` is advertised, but the software packing/unpacking is still explicit MSB-oriented around the hardware shift register; correctness depends on hardware interpreting the mode.
- Transfer granularity is constrained to up to 4 bytes per shift command, which can be inefficient for large messages.

## Test and Build Signals
- Build signal: `CONFIG_SPI_AR934X` selects `spi-ar934x.o`.
- Probe requires an enabled unnamed clock and an MMIO resource.
- Tests should exercise all advertised BPW values, all three chip-selects, low/high speed boundary handling, RX-only/TX-only transfers, and final-transfer termination behavior.
