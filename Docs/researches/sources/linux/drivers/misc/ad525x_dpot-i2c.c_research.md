# Research: sources/linux/drivers/misc/ad525x_dpot-i2c.c

## Purpose
This file is the I2C bus adapter for the Analog Devices AD525x digital potentiometer driver family. It translates the core driver's abstract bus operations into SMBus byte and word transactions, registers an I2C driver, and passes matched chip IDs to the shared AD525x core.

## Important APIs/Data Structures
- `write_d8()`, `write_r8d8()`, and `write_r8d16()` wrap SMBus byte, byte-data, and word-data writes.
- `read_d8()`, `read_r8d8()`, and `read_r8d16()` wrap SMBus byte, byte-data, and word-data reads.
- `bops` is the `struct ad_dpot_bus_ops` table consumed by the shared core.
- `ad_dpot_i2c_probe()` checks adapter capability and calls `ad_dpot_probe()`.
- `ad_dpot_i2c_remove()` calls `ad_dpot_remove()`.
- `ad_dpot_id[]` maps I2C device names such as `ad5258`, `ad5241`, `ad5282`, `ad5274`, and related parts to core chip IDs.

## Control Flow
When an I2C device matches `ad_dpot_id[]`, probe builds a small `struct ad_dpot_bus_data` containing the I2C client pointer and bus-ops table. It verifies `I2C_FUNC_SMBUS_WORD_DATA` support on the adapter; if missing, probe fails with `-EIO`. Otherwise it passes the device, bus data, matched driver data, and matched name to the shared core. Remove delegates cleanup to the shared core.

## Dependencies
- Linux I2C and module APIs.
- Local `"ad525x_dpot.h"` provides chip ID constants, `struct ad_dpot_bus_ops`, `struct ad_dpot_bus_data`, and core entry points.
- The shared core must be built through `CONFIG_AD525X_DPOT`; this file is selected by `CONFIG_AD525X_DPOT_I2C`.

## Integration Points
- Kconfig exposes this file as `support I2C bus connection`, and the misc Makefile builds it as `ad525x_dpot-i2c.o`.
- The I2C device table supports module autoloading through `MODULE_DEVICE_TABLE(i2c, ad_dpot_id)`.
- The shared AD525x core owns sysfs behavior, device-specific interpretation, and cleanup; this file only supplies bus access and ID matching.

## Risks
- Probe requires SMBus word-data functionality even though some devices may only need byte operations, so adapters with narrower SMBus support are rejected.
- SMBus word endianness and device register expectations are delegated directly to `i2c_smbus_read_word_data()` and `i2c_smbus_write_word_data()`.
- The ID table must stay aligned with the shared core's supported chip ID constants; drift causes wrong device behavior or failed probes.

## Test/Build Signals
- Build signal is successful compilation with `CONFIG_AD525X_DPOT_I2C`.
- Runtime probe should fail cleanly with `SMBUS Word Data not Supported` on inadequate adapters.
- Successful binding should call the shared core and expose the userspace/sysfs interface documented for AD525x digital potentiometers.
