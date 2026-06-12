# Research: sources/linux/drivers/misc/amd-sbi/rmi-i2c.c

## Purpose
Provides I2C and I3C bus front ends for AMD SB-RMI devices, creating shared protocol state, optional hwmon sensors, and miscdevice access.

## Important APIs/Data Structures
`sbrmi_common_probe()` allocates `struct sbrmi_data`, initializes the regmap/mutex, enables alerts, caches max power, stores address, and registers child interfaces. `sbrmi_regmap_config` uses 8-bit register addresses; `sbrmi_regmap_config_ext` uses 16-bit little-endian register addresses for revision `0x21` and later. The file registers both `i2c_driver` and `i3c_driver` through `module_i3c_i2c_driver()`.

## Control Flow
I2C probe creates an 8-bit regmap, reads `SBRMI_REV`, switches to a 16-bit regmap for newer revisions, then calls common probe. I3C probe first filters for SB-RMI instance id, performs the same revision/regmap selection, and passes the dynamic address. Remove functions deregister the miscdevice.

## Dependencies
Depends on I2C, I3C, OF matching, regmap I2C/I3C backends, mutexes, and internal SB-RMI core functions.

## Integration Points
Device tree compatible string is `"amd,sbrmi"` for I2C. I3C matching uses AMD extra-info IDs. Common probe calls `create_hwmon_sensor_device()` and `create_misc_rmi_device()`, linking bus discovery to user-visible interfaces.

## Risks
The revision switch exists to avoid bus corruption from using one-byte register addresses on newer platforms. Probe can fail if alert enable or max-power mailbox transaction fails. I3C matching by instance id is necessary because PID matching alone is too broad.

## Test/Build Signals
Build should cover I2C-only and I3C-enabled kernels. Runtime tests should confirm revision `0x20` keeps 8-bit addressing, revision `0x21+` switches to 16-bit addressing, alerts are enabled, miscdevice names include the address, and remove deregisters cleanly.
