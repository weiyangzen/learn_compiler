# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_sw.h

## Purpose
Declares the DCE software I2C engine state, timing constants, and public software-backend functions.

## Important APIs/data structures
- Constants: `DCE_I2C_DEFAULT_I2C_SW_SPEED`, `I2C_SW_RETRIES`, and `I2C_SW_TIMEOUT_DELAY`.
- `struct dce_i2c_sw` stores active `struct ddc`, `struct dc_context`, derived clock delay, and current speed.
- `dce_i2c_sw_construct()`, `dce_i2c_submit_command_sw()`, and `dce_i2c_engine_acquire_sw()` expose construction, command submission, and DDC acquisition.

## Control flow
This header has no runtime flow. The implementation uses the constants to bound start-condition and SCL clock-stretch retries and fills `struct dce_i2c_sw` during acquisition/speed setup.

## Dependencies
Relies on `struct ddc`, `struct dc_context`, `struct resource_pool`, and `struct i2c_command` declarations from the broader DC include graph. It is included by `dce_i2c.h`, making the SW backend visible to the top-level I2C dispatcher.

## Integration points
The top-level DCE I2C code instantiates `struct dce_i2c_sw` on the stack and calls these functions as fallback. The same command and payload structures used by hardware I2C are passed to this backend.

## Risks
The struct has no embedded ownership or locking state beyond the active DDC pointer, so callers must keep one engine instance per active transaction. Timing constants are conservative but hard-coded; changing them affects all software I2C fallback behavior.

## Test/build signals
Compile-time signals are successful inclusion through `dce_i2c.h` and linkage with `dce_i2c_sw.c`. Runtime validation is software fallback successfully completing DDC I2C reads/writes.
