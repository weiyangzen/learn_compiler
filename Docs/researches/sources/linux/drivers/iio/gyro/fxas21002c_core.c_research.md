# Research: sources/linux/drivers/iio/gyro/fxas21002c_core.c

## Purpose
This file implements the shared IIO core for the NXP FXAS21002C three-axis gyroscope, including regmap fields, regulators, runtime PM, direct reads/writes, optional data-ready trigger, and triggered buffering.

## Important APIs/Data Structures
- `struct fxas21002c_data` stores regmap, regmap fields, IRQ, regulators, cached mode/chip ID, mutex, trigger, timestamp, and buffer.
- Reg-field definitions map named fields from `fxas21002c.h` to register bit ranges.
- Conversion helpers translate ODR, LPF, HPF, and range values between register fields and IIO units.
- `fxas21002c_core_probe()` and `fxas21002c_core_remove()` are exported in namespace `IIO_FXAS21002C`.

## Control Flow
Core probe allocates IIO state, creates all regmap fields, gets and enables regulators, validates `WHO_AM_I`, puts the chip in standby, sets default ODR to 200 Hz, configures channels, optionally registers a data-ready trigger, sets up a triggered buffer, enables runtime PM, and registers the IIO device. Direct reads use PM get/put around temperature and axis register access. Writes update sample frequency, filters, or range using mode-safe register writes.

## Dependencies
The core depends on regmap/regmap-field APIs, regulator APIs, IIO core, IIO triggered buffers, trigger support, IRQ helpers, firmware IRQ/property helpers, and runtime/system PM.

## Integration Points
I2C and SPI wrappers provide the regmap and IRQ. Kconfig `FXAS21002C` selects buffer/trigger support and hidden bus symbols. User space receives raw X/Y/Z and temp values plus sample-frequency, LPF, HPF, and scale controls.

## Risks
Field ordering must match the header enum. Some register writes require standby/ready/active mode sequencing; failed PM transitions can leave stale `prev_mode`. IRQ polarity/open-drain properties influence data-ready behavior. The trigger setup logs INT2 use even after testing INT1, so diagnostics need careful reading.

## Test/Build Signals
Build with `CONFIG_FXAS21002C` and I2C/SPI wrappers. Runtime signals include regulator enablement, accepted chip IDs `0xD6` or `0xD7`, default ODR programming, readable raw axes, writable ODR/filter/scale settings, triggered-buffer samples, and clean runtime suspend/resume.
