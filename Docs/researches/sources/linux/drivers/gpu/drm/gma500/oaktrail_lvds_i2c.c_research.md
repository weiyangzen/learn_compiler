# Research: sources/linux/drivers/gpu/drm/gma500/oaktrail_lvds_i2c.c

## Purpose
Implements an Atom E6xx LPC GPIO bit-banged I2C bus used as an LVDS DDC fallback on Oaktrail systems.

## Important APIs/Data Structures
Public API is `oaktrail_lvds_i2c_init()`, returning a `struct gma_i2c_chan`. The file defines LPC GPIO register offsets (`RGIO`, `RGLVL`, etc.) and uses `GPIO_CLOCK`/`GPIO_DATA` lines for GPIOSUS[3]/[4].

## Control Flow
Init allocates a channel, points `chan->reg` at `dev_priv->lpc_gpio_base`, fills I2C bit algorithm callbacks, raises clock/data, delays, and registers the adapter with `i2c_bit_add_bus()`. Callback reads switch lines to input and sample `RGLVL`; writes switch direction/value through LPC IO ports.

## Dependencies
Depends on Linux I2C bit-bang support, IO port accessors `inl/outl`, and `lpc_gpio_base` discovered in `psb_driver_load()` for MRST/Oaktrail.

## Integration Points
Used by `oaktrail_lvds.c` when the standard I2C adapter cannot provide EDID and LPC GPIO is available.

## Risks
No explicit destroy function is provided; callers must use `gma_i2c_destroy()` because the structure layout matches. IO port programming assumes the LPC base is valid and enabled. Timing is fixed at 100 usec, slower than the generic GPIO I2C path.

## Test/Build Signals
Runtime signals are successful adapter registration and EDID reads over the LPC fallback path. Failure returns `ERR_PTR()` with the I2C registration error.
