# Research: sources/linux/drivers/macintosh/therm_adt746x.c

## Purpose
`therm_adt746x.c` controls ADT7460/ADT7467 thermostat/fan chips used in iBook G4 and Aluminum PowerBook G4 systems. It monitors temperatures, lowers chip thermal limits, manages fan PWM, and exposes legacy temperature/fan sysfs files.

## Important APIs/Data Structures
- `struct thermostat` stores the I2C client, cached temperatures, limits, fan state, PWM inversion bits, monitor thread, compatibility platform device, and chip type.
- Register arrays such as `TEMP_REG`, `LIMIT_REG`, `MANUAL_MODE`, and `FAN_SPD_SET` encode chip register layout.
- Module parameters `limit_adjust`, `fan_speed`, and `verbose` tune behavior.
- `thermostat_driver` is an I2C driver for `MAC,adt7460` and `MAC,adt7467`.

## Control Flow
Probe verifies OF sensor parameter version, reads sensor locations, allocates state, starts/configures the chip, saves original limits, writes safer limits, records PWM inversion, sets initial fan mode, starts the `kfand` monitor thread, and creates compatibility sysfs files under an OF platform device. The monitor sleeps two seconds, reads sensors when manual fan logic is enabled, and adjusts fan speed with hysteresis based on sensor limit deltas. Removal deletes sysfs files, stops the thread, restores original limits, returns fans to automatic mode, and frees state.

## Dependencies
It depends on I2C core, OF properties, platform-device creation for legacy ABI, kernel threads/freezer, module parameters, and PowerMac I2C module autoloading when `CONFIG_I2C_POWERMAC` is absent.

## Integration Points
User-visible integration includes sysfs attributes for temperatures, limits, fan speeds, specified fan speed, and limit adjustment. Hardware integration is through the I2C driver and Apple OF sensor metadata.

## Risks
The monitor logic uses global `sensor_location`, `fan_speed`, and `limit_adjust`, so multiple devices would share settings. Several I2C write/read failures are not fatal after probe. The sysfs store helpers use `simple_strtol()` and have limited validation. Incorrect fan/limit settings can affect thermal safety.

## Test/Build Signals
Build requires I2C and OF support. Runtime signals include probe logs identifying ADT7460/ADT7467, `kfand` thread creation, sysfs temperature/fan files, fan speed changes under thermal load, and restoration of original limits on driver removal.
