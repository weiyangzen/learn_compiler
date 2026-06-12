# Research: sources/linux/include/linux/platform_data/i2c-imx.h

## Purpose
This header defines platform data for i.MX/MXC I2C controllers. It currently carries the requested bus bitrate.

## Important APIs/data structures
- `struct imxi2c_platform_data` contains `bitrate`, the desired bus speed in Hz.

## Control flow
Platform setup passes the bitrate before the I2C controller driver probes. The driver uses it to calculate and program the hardware clock dividers for the bus.

## Dependencies
The header relies on `u32` from the surrounding kernel type environment and has no additional includes.

## Integration points
i.MX board files and the MXC I2C controller driver integrate through this platform-data structure.

## Risks
Unsupported or inaccurate bitrate values can lead to out-of-spec I2C timing. The header has no flags for quirks, so any additional board constraints must be represented elsewhere.

## Test/build signals
Build signals include MXC I2C driver compilation with this struct. Runtime checks should verify the programmed bus clock and successful transfers at the requested speed.
