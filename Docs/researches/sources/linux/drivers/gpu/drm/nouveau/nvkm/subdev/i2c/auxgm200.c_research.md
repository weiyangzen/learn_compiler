# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxgm200.c

## Purpose
Implements the GM200-era AUX hardware access path with register init/fini behavior suited to GM200 and later pad control.

## Important APIs/Data Structures
Defines `struct gm200_i2c_aux`, GM200-specific init/fini helpers, a function table, and `gm200_i2c_aux_new` for pad factories.

## Control Flow
Construction binds an AUX object to a pad and hardware index. Init configures the AUX channel registers, transfers execute through the function-table hook, and fini returns the channel to a quiescent state.

## Dependencies
Depends on `auxch.h` and MMIO access through the Nouveau device object.

## Integration Points
Used by GM200 pad constructors and the GM200 I2C function table, including platforms where GSP may also control parts of display behavior.

## Risks
GM200 AUX register layout differs from older generations. Wrong init/fini values can interfere with HPD or link training. Firmware-managed systems may add ordering constraints around autodpcd.

## Test/Build Signals
Successful DP AUX transfers, stable HPD interrupts, and no AUX timeouts on GM200-class devices validate the implementation.
