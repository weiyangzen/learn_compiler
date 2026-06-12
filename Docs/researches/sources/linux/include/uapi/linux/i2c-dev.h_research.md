# Research: sources/linux/include/uapi/linux/i2c-dev.h

## Purpose
This header defines the `/dev/i2c-*` ioctl ABI. It exposes adapter retry/timeout controls, slave address selection, functionality queries, combined I2C transfers, SMBus transfers, ten-bit addressing, and packet error checking.

## Important APIs and Data Structures
Ioctl constants include `I2C_RETRIES`, `I2C_TIMEOUT`, `I2C_SLAVE`, `I2C_SLAVE_FORCE`, `I2C_TENBIT`, `I2C_FUNCS`, `I2C_RDWR`, `I2C_PEC`, and `I2C_SMBUS`. `struct i2c_smbus_ioctl_data` wraps SMBus transfer parameters. `struct i2c_rdwr_ioctl_data` carries an array of `struct i2c_msg` and a count.

## Control Flow
User space opens an adapter node, optionally queries capabilities, selects a target address or ten-bit mode, and issues SMBus or combined I2C transfers with caller-owned buffers.

## Dependencies
It includes `<linux/types.h>` and `<linux/compiler.h>` and relies on `struct i2c_msg` and SMBus definitions from `linux/i2c.h` in normal use.

## Integration Points
It integrates with the i2c-dev character-device driver and user tools/libraries that talk directly to I2C adapters.

## Risks
Pointer-bearing transfer structs need careful compat handling. `I2C_SLAVE_FORCE` can override kernel driver ownership. Callers must check `I2C_FUNCS` before using ten-bit, protocol-mangling, or SMBus capabilities.

## Test and Build Signals
Build signals include i2c-tools style utilities compiling. Runtime signals include adapter capability masks, successful read/write transfers, repeated-start `I2C_RDWR` sequences, SMBus PEC behavior, and clean errors for unsupported functions.
