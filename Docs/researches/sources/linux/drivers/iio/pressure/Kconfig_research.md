# Research: sources/linux/drivers/iio/pressure/Kconfig

## Purpose
This Kconfig menu declares selectable Linux IIO pressure sensor drivers and their bus/core dependencies. It controls which pressure modules are available and which helper subsystems are selected for each driver.

## Important APIs/Data Structures
- The `menu "Pressure sensors"` groups all pressure-related IIO configuration symbols.
- Core/bus split symbols include `ABP2030PA` with `ABP2030PA_I2C`/`ABP2030PA_SPI`, `BMP280` with `BMP280_I2C`/`BMP280_SPI`, `HSC030PA` with I2C/SPI transport symbols, and similar MPR/MS5611/MPL/ZPA patterns.
- `select` statements pull in `REGMAP`, `REGMAP_I2C`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, HID sensor helpers, or transport cores as needed.

## Control Flow
Kconfig has no runtime control flow. At configuration time, visible bus options select hidden core symbols; dependencies prevent impossible combinations, such as SPI transport without `SPI_MASTER` or I2C transport without `I2C`.

## Dependencies
- Depends on kernel configuration symbols for I2C, SPI, HID sensor hub, ChromeOS EC sensor core, CRC8, regmap, and IIO buffering.
- Help text defines expected module names for modular builds.

## Integration Points
- Feeds `sources/linux/drivers/iio/pressure/Makefile`, where matching `CONFIG_*` symbols decide object inclusion.
- Bus wrapper symbols select core modules so common code is linked when a transport driver is enabled.
- User-visible options are the entry point for enabling these drivers in defconfigs or distro kernels.

## Risks
- Missing `select` entries cause link/build failures when a source file uses helpers from an unselected subsystem.
- Hidden core symbols must stay aligned with Makefile object names and module import namespaces.
- Alphabetical-order maintenance comments imply merge conflicts are likely if new drivers are inserted casually.

## Test/Build Signals
- `make oldconfig`/`menuconfig` should show only bus options whose dependencies are satisfiable.
- Compile coverage should include built-in and module combinations for split core/transport drivers.
- Link errors around regmap, triggered buffer, or namespace imports are strong signals of Kconfig dependency drift.
