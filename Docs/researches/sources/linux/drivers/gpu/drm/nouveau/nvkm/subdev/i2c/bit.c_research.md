# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bit.c

## Purpose
Implements software bit-banged I2C transfers over Nouveau bus drive/sense callbacks for hardware without a higher-level I2C controller path.

## Important APIs/Data Structures
Important helpers include `nvkm_i2c_drive_scl`, `nvkm_i2c_drive_sda`, `nvkm_i2c_sense_scl`, `nvkm_i2c_sense_sda`, `nvkm_i2c_raise_scl`, `i2c_start`, `i2c_stop`, `i2c_bitw`, `i2c_bitr`, `nvkm_i2c_get_byte`, `nvkm_i2c_put_byte`, `i2c_addr`, and `nvkm_i2c_bit_xfer`. Timing constants include `T_TIMEOUT`, `T_RISEFALL`, and `T_HOLD`.

## Control Flow
A transfer emits START, addresses each message, writes or reads bytes bit by bit with ACK/NACK handling, and emits STOP. Clock raising waits for SCL to be sensed high to support clock stretching and timeout detection.

## Dependencies
Depends on `bus.h` for the drive/sense callbacks and Linux I2C message definitions.

## Integration Points
Used as the `.xfer` implementation by generation-specific bus objects such as NV04/NV50/GF119 when no native controller handles the transaction.

## Risks
Timing is conservative and hardware-dependent. Stuck SCL/SDA lines, missing ACK handling, or bad delay units can make EDID/DDC access fail. Error paths must leave STOP on the bus when possible.

## Test/Build Signals
Runtime signals are successful DDC transactions, lack of timeout messages, and correct I2C adapter functionality reported through the Linux I2C core.
