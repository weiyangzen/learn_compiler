# Research: sources/linux/include/linux/mv643xx_i2c.h

## Purpose
This header defines platform data for the Marvell MV64XXX I2C controller driver. It supplies controller naming and timing parameters for non-discoverable platform devices.

## Important APIs/Data Structures
- `MV64XXX_I2C_CTLR_NAME` defines the platform driver/controller name.
- `struct mv64xxx_i2c_pdata` contains `freq_m`, `freq_n`, and `timeout` in milliseconds.

## Control Flow
There are no functions. Platform code fills `struct mv64xxx_i2c_pdata`; the I2C controller driver uses the values during probe to configure clock divisors and timeout handling.

## Dependencies
The header depends only on `linux/types.h` for fixed-width integer types.

## Integration Points
It integrates board/platform setup with the MV64XXX I2C bus driver and, indirectly, the Linux I2C core once the controller registers an adapter.

## Risks
Incorrect frequency divisor values can produce invalid bus timings. Timeout values that are too short can fail legitimate transfers; values too long can delay error recovery.

## Test/Build Signals
Build signals are platform and driver compilation. Runtime tests should validate controller probe, I2C transfer success at expected bus rate, timeout behavior on stuck buses, and compatibility with attached devices.
