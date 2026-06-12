# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-i2c.h

## Purpose
This header declares DDBridge I2C lifecycle functions and provides small inline helper routines for common I2C read/write patterns used across the driver.

## Important APIs/Data Structures
Declared functions are `ddb_i2c_release()` and `ddb_i2c_init()`. Helper functions include `i2c_io`, `i2c_write`, `i2c_read`, `i2c_read_regs`, `i2c_read_regs16`, `i2c_write_reg16`, `i2c_write_reg`, `i2c_read_reg16`, and `i2c_read_reg`.

## Control Flow
The helpers construct `struct i2c_msg` arrays and call `i2c_transfer`, returning `0` on the expected message count and `-1` otherwise. There is no stateful flow in the header beyond passing adapter, address, register, and buffer arguments.

## Dependencies
It includes Linux I2C APIs and `ddbridge.h`. Many helpers are marked `__maybe_unused` because different source files include this header but do not use every helper.

## Integration Points
`ddbridge-core.c` uses these helpers for module probing, tuner pings, EEPROM/serial reads, LED control, and temperature access. `ddbridge-i2c.c` implements the lifecycle functions.

## Risks
The helper return convention is `-1` rather than a normal Linux errno, so callers generally treat any nonzero as failure. 16-bit register helpers send big-endian register addresses, which must match each device's protocol. They do not retry or recover from bus errors.

## Test/Build Signals
Compilation validates prototypes and static inline use. Runtime validation is indirect through successful I2C probing and sysfs operations that read or write device registers.
