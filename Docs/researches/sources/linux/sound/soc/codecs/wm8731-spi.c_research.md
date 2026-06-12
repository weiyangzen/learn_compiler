# Research: sources/linux/sound/soc/codecs/wm8731-spi.c

## Purpose
This file is the SPI transport wrapper for the WM8731 codec driver. It creates SPI-backed private state and regmap, then delegates the common codec setup to `wm8731_init()`.

## Important APIs/Data Structures
The file defines the `wlf,wm8731` OF match table and `wm8731_spi_driver`. It uses `struct wm8731_priv`, `wm8731_regmap`, and `wm8731_init()` from `wm8731.h`.

## Control Flow
`wm8731_spi_probe()` allocates private state, stores it with `spi_set_drvdata()`, initializes the regmap via `devm_regmap_init_spi()`, logs regmap errors, and calls the common initializer. `module_spi_driver()` registers/unregisters the SPI driver.

## Dependencies
The wrapper depends on Linux SPI, module/device-table support, regmap declarations from the WM8731 header, and the shared codec implementation in `wm8731.c`.

## Integration Points
This file binds WM8731 devices on SPI buses. Once the SPI regmap exists, all regulator, clock, reset, control, DAPM, and DAI integration is handled by `wm8731_init()`.

## Risks
There is no SPI device ID table and no chip ID readback in this wrapper, so matching relies on driver name or OF compatible data. Any mismatch in shared regmap formatting would affect all SPI register writes.

## Test/Build Signals
Build coverage requires SPI, regmap, and the common WM8731 core. Runtime validation should confirm SPI probe, regmap creation, shared initialization success, and working register writes for reset and playback/capture setup.
