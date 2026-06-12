# Research: sources/linux/drivers/spi/spi-gpio.c

## Purpose
Generic GPIO bit-banged SPI host driver. It provides a fallback SPI controller when no native SPI hardware is available or when pins are intentionally controlled through GPIO descriptors/platform data.

## Important APIs/Data Structures
- `struct spi_gpio` contains `struct spi_bitbang`, SCK/MISO/MOSI descriptors, and optional chip-select GPIO descriptor array.
- Bitbang callbacks include mode-specific `txrx_word` functions, `chipselect`, `set_line_direction`, and `set_mosi_idle`.
- GPIO APIs are used through `devm_gpiod_get_optional()`, `devm_gpiod_get()`, `gpiod_set_value_cansleep()`, and direction helpers.
- `spi-bitbang-txrx.h` supplies the bit-level clocking routines called by the per-mode word functions.

## Control Flow
- `spi_gpio_probe()` allocates a host, handles firmware-node versus legacy platform-data setup, requests GPIOs, configures controller flags and mode support, initializes the bitbang structure, and registers the controller.
- `spi_gpio_setup()` initializes any explicit CS GPIO direction and delegates to `spi_bitbang_setup()`.
- `spi_gpio_chipselect()` sets the idle clock polarity when active and drives optional CS GPIOs according to `SPI_CS_HIGH`.
- Mode-specific TX/RX functions dispatch to big-endian or little-endian bitbang helpers depending on `SPI_LSB_FIRST`.
- `spi_gpio_set_direction()` switches MOSI direction for 3-wire mode and can emit a high-impedance turnaround cycle for `SPI_3WIRE_HIZ`.

## Dependencies
- Depends on SPI core, `spi_bitbang`, GPIO descriptor consumer APIs, platform device probing, and firmware-node or legacy `spi_gpio_platform_data`.
- Uses `sck` as mandatory GPIO; `mosi` and `miso` are optional depending on direction and 3-wire behavior.

## Integration Points
- Registers an OF-compatible platform driver for `spi-gpio` and a platform alias `spi_gpio`.
- Integrates with SPI GPIO descriptor support via `host->use_gpio_descriptors`.
- Sets `SPI_CONTROLLER_GPIO_SS` so the local chip-select callback always runs in addition to SPI core GPIO handling.
- Supports common software SPI modes: CPOL/CPHA, 3-wire, high-impedance turnaround, CS_HIGH, LSB_FIRST, and MOSI idle polarity.

## Risks
- Timing is best-effort; `spidelay()` is intentionally empty, so requested transfer speeds are not accurately enforced.
- Missing MOSI/MISO pins change controller flags and behavior; misdeclared GPIOs can silently produce half-duplex or RX-only behavior.
- 3-wire direction changes can leave lines floating without external pulls, which the driver comments call out.
- Bit-banged transfers use sleepable GPIO calls, so latency and throughput are limited and platform-dependent.

## Test/Build Signals
- Build requires SPI bitbang and GPIO descriptor support.
- Probe tests should cover firmware-node GPIO descriptors and legacy platform data.
- Runtime tests should cover all four SPI modes, LSB-first, no-MOSI/no-MISO configurations, 3-wire HIZ turnaround, CS polarity, and cleanup/setup sequencing.
