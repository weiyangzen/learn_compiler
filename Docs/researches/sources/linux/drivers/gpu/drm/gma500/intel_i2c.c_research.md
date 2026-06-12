# Research: sources/linux/drivers/gpu/drm/gma500/intel_i2c.c

## Purpose
Provides a generic GPIO bit-banged I2C adapter for GMA display registers. It is used for DDC and panel/backlight control paths that need simple software I2C over Intel GPIO registers.

## Important APIs/Data Structures
The exported local API is `gma_i2c_create()` and `gma_i2c_destroy()`. It uses `struct gma_i2c_chan` from `psb_intel_drv.h`, which embeds an `i2c_adapter`, `i2c_algo_bit_data`, target address, DRM device pointer, and GPIO register offset.

## Control Flow
`gma_i2c_create()` allocates a channel, fills adapter metadata and bit-algorithm callbacks, registers the adapter with `i2c_bit_add_bus()`, then raises SDA/SCL. The callbacks read and write the GPIO clock/data direction and value bits while preserving pull-up-disable bits. Destroy unregisters the adapter and frees the channel.

## Dependencies
Depends on Linux I2C bit-bang infrastructure, `REG_READ/REG_WRITE` from `psb_drv.h`, and GPIO bit definitions from `psb_intel_reg.h`/driver headers.

## Integration Points
Used by `psb_intel_lvds.c` for LVDS DDC and LVDS backlight I2C, and shares `struct gma_i2c_chan` with the Oaktrail LPC I2C implementation.

## Risks
The adapter assumes the caller passes a valid GPIO register and does no hardware capability probing. `out_free` is used both for allocation and registration failure, which is correct but gives callers only a NULL result. Timings are fixed and may be marginal on unusual boards.

## Test/Build Signals
Build signal is successful compile with I2C algorithm support. Runtime signal is successful `i2c_bit_add_bus()`, EDID/backlight I2C transactions, and no stuck SDA/SCL symptoms during display probe.
