# Research: sources/linux/drivers/input/misc/cma3000_d0x_i2c.c

## Purpose
This file implements the I2C transport wrapper for the CMA3000-D0x accelerometer core. It provides SMBus byte read/write callbacks, binds the I2C ID, and bridges I2C PM/remove operations to the shared core.

## Important APIs and Data Structures
`cma3000_i2c_bops` is the `struct cma3000_bus_ops` instance with `BUS_I2C`, I2C control-mode bits, `cma3000_i2c_read()`, and `cma3000_i2c_set()`.

`cma3000_i2c_probe()` calls `cma3000_init()`. `cma3000_i2c_remove()` calls `cma3000_exit()`. PM callbacks call `cma3000_suspend()` and `cma3000_resume()`.

## Control Flow
Probe delegates all hardware detection and input registration to the core, then stores the returned state in I2C client data. Remove retrieves that state and frees it through the core. Suspend/resume retrieve the same state and call exported core helpers.

## Dependencies
The wrapper depends on I2C SMBus byte operations, Linux input bus constants through `<linux/input/cma3000.h>`, PM helpers, and local `cma3000_d0x.h`.

## Integration Points
It binds to I2C ID `cma3000_d01` and registers an I2C driver named `cma3000_i2c_accl`. Platform data and IRQ are still required by the core.

## Risks
There is no adapter-functionality check in this wrapper before using SMBus byte operations. Probe failure is entirely determined by the core. Since the core uses manual allocation, missing or incorrect remove cleanup would leak resources, but this file does call `cma3000_exit()`.

## Test and Build Signals
Build requires the CMA3000 core exports. Runtime tests should verify SMBus read/write error logging, successful I2C probe with platform data and IRQ, remove cleanup, and PM callbacks preserving open/suspend state through the core.
