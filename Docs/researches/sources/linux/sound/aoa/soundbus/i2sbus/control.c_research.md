# Research: sources/linux/sound/aoa/soundbus/i2sbus/control.c

## Purpose
Manages shared control registers and clock/cell ownership for Apple I2S soundbus devices under a macio controller.

## Important APIs/Data Structures
`i2sbus_control_init()`, `i2sbus_control_destroy()`, `i2sbus_control_add_dev()`, `i2sbus_control_remove_dev()`, `i2sbus_control_enable()`, `i2sbus_control_cell()`, and `i2sbus_control_clock()` operate on `struct i2sbus_control` and `struct i2sbus_dev`.

## Control Flow
Initialization maps the macio control resource. Devices are added to the shared control object, can enable/disable bus bits, select cell state, and program clock divisors/source bits through masked register updates. Removal clears association with the control object.

## Dependencies
Depends on macio device resources, memory-mapped I/O helpers, I2S bus internal structures from `i2sbus.h`, and register bit definitions used by the I2S core.

## Integration Points
Used by the I2S bus core/PCM pieces to coordinate hardware controls for soundbus devices consumed by the layout fabric.

## Risks
Register masks must preserve unrelated I2S cells on shared hardware. Control object lifetime must outlive attached devices, and MMIO mapping failures must be handled before device attachment.

## Test/Build Signals
Runtime signals include successful MMIO mapping, I2S cell enable/disable, clock configuration changes, and clean destroy/unmap when the macio device is removed.
