# Research: sources/linux/drivers/spi/spi-meson-spifc.c

## Purpose
`spi-meson-spifc.c` implements the Amlogic Meson SPIFC SPI flash controller as a generic one-CS SPI host. It uses a 64-byte internal buffer and regmap-based MMIO programming to perform chunked transfers.

## Important APIs/data structures
- `struct meson_spifc` stores the SPI host, regmap, clock, and device pointer.
- `spifc_regmap_config` defines 32-bit register access with 4-byte stride.
- Transfer helpers include `meson_spifc_setup_speed`, `meson_spifc_fill_buffer`, `meson_spifc_drain_buffer`, `meson_spifc_wait_ready`, and `meson_spifc_txrx`.
- PM ops implement system and runtime suspend/resume around clock state and controller reinitialization.

## Control flow
Probe allocates a host, maps MMIO, creates a regmap, enables the clock, computes speed range, sets one chip select and 8-bit word support, initializes hardware, enables runtime PM, and registers the controller. A transfer sets the divider, disables AHB mode, chunks data into at most 64 bytes, fills TX buffer when present, configures DOUT/DIN phases and CS hold based on `cs_change` and last-transfer status, starts the user command, waits for transition done, drains RX when requested, and re-enables AHB mode.

## Dependencies
The driver depends on platform/OF, regmap MMIO, clocks, runtime PM, SPI core, and jiffies-based polling. Source-visible module wiring uses `module_platform_driver(meson_spifc_driver)` and `MODULE_DEVICE_TABLE(of, meson_spifc_dt_match)`.

## Integration points
OF compatibles are `amlogic,meson6-spifc` and `amlogic,meson-gxbb-spifc`. It registers a platform driver named `meson-spifc`, supports one chip select, 8-bit words, runtime PM, and regular SPI transfers rather than a `spi-mem` interface.

## Risks
The controller buffer is 64 bytes, so all longer transfers rely on chunking and correct CS retention. Speed divider calculation uses integer division and clamps only through host min/max values. Partial word copies use direct `u32 *` casts where alignment should be considered. Ready wait has a fixed 5 ms timeout.

## Test/build signals
Source-level build signals include the platform-driver declaration, OF table export, PM ops structure, and module metadata. Runtime validation should check probe, runtime suspend/resume, 8-bit transfers longer than 64 bytes, RX/TX/full-duplex behavior, and CS behavior across multi-transfer messages.
