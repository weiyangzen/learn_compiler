# Research: sources/linux/drivers/mfd/arizona-i2c.c

## Purpose
Implements the I2C bus interface for Arizona codec MFD devices. It selects the correct I2C regmap configuration for the matched codec type and delegates all shared initialization to `arizona_dev_init()`.

## Important APIs/Data Structures
- `arizona_i2c_probe()` maps match data to WM5102, WM5110/WM8280, WM8997, WM8998/WM1814 regmap configs.
- `arizona_i2c_remove()` calls `arizona_dev_exit()`.
- I2C and OF match tables provide device type IDs.
- The driver attaches `arizona_pm_ops` from the core.

## Control Flow
Probe obtains type from I2C/OF match data, checks whether the corresponding variant support is compiled in, allocates `struct arizona`, initializes the I2C regmap, fills type/device/IRQ fields, and calls the core initializer. Removal retrieves parent state and calls the core exit path.

## Dependencies
Depends on I2C, regmap I2C, PM runtime hooks, variant regmap symbols from `arizona.h`, and the bus-independent core.

## Integration Points
This file is the I2C entry point for Arizona MFD children. It does not create children directly; it supplies the transport regmap and device identity to `arizona-core.c`.

## Risks
Compiled-out variant support produces `-EINVAL` despite a matching DT/I2C ID. Incorrect match data selects the wrong register map and can fail ID verification later. The remove path assumes core initialization stored driver data.

## Test/Build Signals
Build with `CONFIG_MFD_WM5102`, `CONFIG_MFD_WM5110`, `CONFIG_MFD_WM8997`, or `CONFIG_MFD_WM8998` as needed. Runtime signals include correct regmap allocation, core probe logs identifying chip revision, and child devices appearing under the I2C device.
