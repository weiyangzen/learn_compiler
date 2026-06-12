# Research: sources/linux/include/uapi/linux/i2c.h

## Purpose
This header defines common I2C and SMBus UAPI structures and capability bits. It supplies the message format used for raw transfers and the data union/transaction constants used for SMBus operations.

## Important APIs and Data Structures
`struct i2c_msg` carries address, flags, length, and buffer pointer. `I2C_M_*` flags describe read/write direction, ten-bit addresses, receive-length blocks, protocol mangling, no-start, stop, and DMA-safe kernel buffers. `I2C_FUNC_*` masks advertise adapter capabilities. `union i2c_smbus_data` and `I2C_SMBUS_*` constants describe SMBus transfer shapes.

## Control Flow
Callers query adapter capabilities, build one or more `i2c_msg` records or an SMBus data union, then invoke the surrounding adapter API or i2c-dev ioctl. The flags determine address phase, data direction, and transfer framing.

## Dependencies
It includes `<linux/types.h>` for fixed-width UAPI fields.

## Integration Points
It is shared by kernel-facing UAPI, `i2c-dev.h`, user-space I2C tools, and drivers or libraries that need stable message and capability encodings.

## Risks
Many flags require matching `I2C_FUNC_*` support. `I2C_M_DMA_SAFE` is kernel-only despite being in the shared struct. SMBus block sizes are bounded by `I2C_SMBUS_BLOCK_MAX`.

## Test and Build Signals
Build signals include i2c-dev users and adapter code compiling. Runtime signals include capability masks matching adapter behavior, successful raw and SMBus transfers, and correct rejection of unsupported flags.
