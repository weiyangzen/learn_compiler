# Research: sources/linux/drivers/net/wireless/ti/wlcore/spi.c

## Purpose

`spi.c` is the SPI bus glue for wlcore. It implements Wilink WSPI initialization, reset, raw read/write transactions with busy-word handling and chunking, regulator-based power control, device-tree family parsing, and platform-device creation for the wlcore chip driver.

## Important APIs and Data Structures

- `struct wl12xx_spi_glue` stores the parent SPI device, child wlcore platform device, and `vwlan` regulator.
- `spi_ops` is the `struct wl1271_if_operations` implementation with `.read`, `.write`, `.reset`, `.init`, `.power`, and `.set_block_size`.
- WSPI command macros encode read/write, fixed address, length, and byte address fields; init command macros encode WSPI mode setup and CRC.
- `wlcore_spi_of_match_table` maps TI compatible strings to `wilink_family_data` entries.
- `wl1271_spi_driver` is registered through `module_spi_driver()`.

## Control Flow

- Probe allocates platform data and glue, assigns `spi_ops`, sets `bits_per_word = 32`, gets the `vwlan` regulator, parses OF family/clock data, calls `spi_setup()`, allocates a platform device named for the family, attaches the SPI IRQ as a resource, attaches platform data, and registers the platform device.
- `wl12xx_spi_reset()` sends an 8-byte all-ones reset command.
- `wl12xx_spi_init()` builds the WSPI init command, calculates CRC7, byte-swaps command words, sends the command, toggles chip select polarity to send extra clocks, then restores normal chip-select behavior.
- `wl12xx_spi_raw_read()` chunks reads at `WSPI_MAX_CHUNK_SIZE`, sends a read command, reads busy words, polls further busy words if necessary, then reads the payload and advances address/buffer unless fixed-address mode is used.
- `wl12xx_spi_raw_write()` sends writes through `__wl12xx_spi_raw_write()` and duplicates ELP wake writes because hardware latency can make the first write unreliable.
- Power is simply regulator enable/disable. Block-size callback is a no-op but present so core code does not fall back to an incorrect TX alignment assumption.

## Dependencies

- Linux SPI APIs: `spi_sync`, `spi_message`, `spi_transfer`, `spi_setup`, `spi_set_drvdata`, and SPI mode flags.
- Regulator framework for `vwlan` power.
- Device-tree APIs for compatible matching and optional clock properties.
- wlcore IO contract through `struct wl1271_if_operations`, shared `wl->buffer_cmd`, `wl->buffer_busyword`, and constants such as `WL1271_BUSY_WORD_LEN`.

## Integration Points

- The child platform device is consumed by chip-family wlcore platform drivers, which ultimately call `wlcore_probe()` in `main.c`.
- The SPI bus ops are used by wlcore IO helpers for firmware boot, register access, command transfer, RX/TX data, and ELP control.
- `wl12xx_spi_init()` and `wl12xx_spi_reset()` are invoked by wlcore power/boot paths through the interface operations.

## Risks

- SPI transaction code assumes 32-bit words and byte-swapped WSPI command layout. Any SPI controller limitation around bits-per-word or chip-select toggling can break initialization.
- Busy-word timeout returns zeroed data and success in one read path after timeout handling, which can mask bus failures until higher layers detect protocol corruption.
- Write chunk transfer arrays are sized by the aggregate buffer limit; callers exceeding `SPI_AGGR_BUFFER_SIZE` only trigger `WARN_ON`.
- ELP wake writes are sent twice intentionally; removing this workaround can reintroduce intermittent wake failures.
- Regulator ownership and platform-device creation must remain paired across probe failure and remove paths.

## Test and Build Signals

- Build signals require SPI, regulator, OF, wlcore IO definitions, and CRC7 helpers.
- Runtime signals include successful WSPI init/reset, firmware boot over SPI, reliable ELP wake/sleep transitions, large aggregate writes split into chunks, and child platform device registration.
- Hardware tests should cover different SPI controllers, chip-select polarity behavior, regulator failure injection, and wl12xx/wl18xx compatible data.
