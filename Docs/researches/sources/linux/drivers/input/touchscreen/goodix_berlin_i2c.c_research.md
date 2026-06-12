# Research: sources/linux/drivers/input/touchscreen/goodix_berlin_i2c.c

## Purpose
`goodix_berlin_i2c.c` is the I2C transport wrapper for the Goodix Berlin core. It creates an I2C regmap with 32-bit register addresses and delegates all device initialization and event handling to `goodix_berlin_probe()`.

## Important APIs/Data Structures
The file defines `goodix_berlin_i2c_regmap_conf`, an input ID with `BUS_I2C`, `goodix_berlin_i2c_probe()`, and a GT9916 `goodix_berlin_ic_data` descriptor. Match tables cover I2C IDs and OF compatible strings.

## Control Flow
Probe obtains chip data from the I2C match, initializes `devm_regmap_init_i2c()`, and calls `goodix_berlin_probe()` with the client device, IRQ, I2C input ID, regmap, and IC descriptor. After that, the common core owns power, input, IRQ, sysfs, and PM behavior.

## Dependencies
It depends on Linux I2C, regmap, input IDs, module infrastructure, and the Berlin shared header.

## Integration Points
The driver registers as `goodix-berlin-i2c`. It attaches `goodix_berlin_pm_ops` and `goodix_berlin_groups` from the core to the bus driver, so suspend/resume and raw register sysfs access are common across transports.

## Risks
The transport assumes the I2C adapter can support raw transfers up to the configured 256-byte maximum. Passing missing match data would leave the core without firmware/IC-info addresses. IRQ must be supplied by firmware/board data because the core rejects non-positive IRQs.

## Test/Build Signals
`module_i2c_driver()` registers the transport. `MODULE_DEVICE_TABLE(i2c, ...)` and `MODULE_DEVICE_TABLE(of, ...)` expose autoload data. Runtime failure signals are mostly returned from regmap initialization or common probe.
