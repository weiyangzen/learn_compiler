# Research: sources/linux/include/linux/platform_data/i2c-ocores.h

## Purpose
This header defines platform data for the OpenCores I2C controller. It supplies register layout, bus/input clocks, endian mode, and optional statically declared child devices.

## Important APIs/data structures
- `struct ocores_i2c_platform_data` contains register offset shift, register I/O width, input clock in kHz, target bus clock in kHz, big-endian register flag, number of attached devices, and a pointer to `i2c_board_info` entries.

## Control flow
Platform setup passes this structure to the Ocores I2C driver. During probe, the driver configures register accessors from shift/width/endian fields, computes bus timing from clock values, registers the adapter, and optionally instantiates listed I2C devices.

## Dependencies
The header references `struct i2c_board_info` and uses standard integer/boolean types; consumers must include the appropriate I2C definitions.

## Integration points
Platform-device setup, memory-mapped OpenCores I2C hardware, I2C adapter registration, and legacy board-info device creation integrate through this pdata.

## Risks
Incorrect register width/shift/endian settings cause invalid controller register accesses. Clock values directly affect I2C timing. `num_devices` must match the board-info array length.

## Test/build signals
Build signals include Ocores I2C driver compilation. Runtime validation should confirm adapter registration, expected bus speed, register access on the target endian/width, and creation/probing of any static devices.
