# Research: sources/linux/sound/soc/codecs/wm8804-spi.c

## Purpose

This file provides the SPI bus binding for the WM8804 S/PDIF transceiver codec driver. It creates a SPI regmap and delegates shared device initialization, ASoC registration, and power management to `wm8804.c`.

## Important APIs and Data Structures

- `wm8804_spi_probe()` initializes `devm_regmap_init_spi()` with `wm8804_regmap_config` and calls `wm8804_probe()`.
- `wm8804_spi_remove()` calls `wm8804_remove()`.
- `wm8804_of_match[]` provides device-tree matching for `wlf,wm8804`.
- `wm8804_spi_driver` binds the SPI device name `wm8804` and shared PM ops.

## Control Flow

On SPI probe, the driver creates a managed regmap for the SPI device and immediately delegates to the common WM8804 probe. On remove, it delegates to common remove. The `module_spi_driver()` macro handles module init and exit registration.

## Dependencies

- Linux SPI, module, and init APIs.
- Local header `wm8804.h` for common driver symbols.
- Shared codec implementation in `wm8804.c`.

## Integration Points

- Device tree nodes with compatible `wlf,wm8804` bind here when instantiated as SPI devices.
- The SPI regmap is the transport used by the common driver for ID reads, reset, PLL programming, DAI setup, and PM register access.
- Runtime PM ops are shared through exported `wm8804_pm`.

## Risks

- The bus file does not define a SPI device ID table, relying on OF or driver-name binding.
- All hardware cleanup is delegated; if common probe partially succeeds, its error paths must unwind regulators and reset state.
- SPI register format must match the shared 8-bit register/8-bit value regmap configuration.

## Test and Build Signals

- Build requires SPI support and successful linkage to `wm8804_regmap_config`, `wm8804_probe()`, `wm8804_remove()`, and `wm8804_pm`.
- Probe validation should include SPI regmap communication and common device ID verification.
- Runtime validation should cover suspend/resume and audio configuration over SPI.
