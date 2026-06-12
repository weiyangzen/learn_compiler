# Research: sources/linux/drivers/spi/spi-ath79.c

## Purpose
`spi-ath79.c` is a bitbang SPI controller driver for Atheros AR71XX/AR724X/AR913X SoCs. It drives SPI pins through the controller's GPIO-like I/O control register and includes a special fast-read `spi_mem` path for memory-mapped flash on hardware chip-select 0.

## Important APIs and Data Structures
- `struct ath79_spi` embeds `struct spi_bitbang`, caches IOC/CTRL state, stores MMIO base and AHB clock, and precomputes a register-read/write delay.
- `ath79_spi_chipselect()` toggles native CS bits in the IOC register.
- `ath79_spi_txrx_mode0()` implements one mode-0 bitbang word.
- `ath79_exec_mem_op()` performs optimized fast-read operations by temporarily leaving GPIO mode and copying from the mapped flash window.

## Control Flow
Probe allocates a SPI host, enables GPIO descriptor support and GPIO chip-select handling, wires bitbang callbacks, maps MMIO, enables the AHB clock, computes MMIO delay compensation from clock rate, enables GPIO-mode SPI access, and starts the bitbang engine.

Normal transfers are handled by `spi_bitbang`: chip-select updates modify cached IOC state, and each mode-0 word writes MOSI, delays, toggles clock high, delays again, and finally reads the read-data-shift register. The memory fast-read path accepts only opcode `0x0b`, data-in direction, 3-byte address, and 1 dummy byte on native CS0 without GPIO CS. It disables GPIO mode, copies directly from `base + address`, re-enables GPIO mode, and restores IOC state.

## Dependencies
- SPI core bitbang framework and `spi_mem`.
- Clock framework, MMIO, platform/OF APIs, and delay helpers.
- OF compatible `qca,ar7100-spi`.

## Integration Points
- Built through `CONFIG_SPI_ATH79` as `spi-ath79.o`.
- Host supports three chip-selects, 1-32 bits per word, GPIO descriptors, `SPI_CONTROLLER_GPIO_SS`, and mode 0 bitbang transfer.
- `mem_ops` bypasses bitbang for a narrow flash-read case on native CS0.

## Risks
- Only `SPI_MODE_0` has a bitbang word implementation; other modes are not wired.
- Speed setup is a TODO; transfer timing is mostly software delay plus MMIO overhead.
- The direct memory path assumes `base + op->addr.val` is a valid readable flash window and only works for a very specific fast-read operation.
- Switching between GPIO mode and memory mapping must restore IOC state correctly to avoid pin glitches.

## Test and Build Signals
- Build signal: `CONFIG_SPI_ATH79` selects `spi-ath79.o`.
- Probe requires MMIO and an enabled `ahb` clock.
- Tests should cover mode-0 byte and multi-byte transfers, CS polarity, all native chip-selects, fast-read success on CS0, fast-read rejection for GPIO/nonzero CS/unsupported op shapes, and removal/shutdown restoration of flash mapping mode.
