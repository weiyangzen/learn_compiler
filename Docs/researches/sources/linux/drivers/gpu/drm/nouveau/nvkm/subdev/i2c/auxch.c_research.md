# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxch.c

## Purpose
Provides generic Nouveau DisplayPort AUX channel infrastructure, including Linux I2C-over-AUX adapter hooks, pad acquire/release, link control forwarding, and lifecycle helpers.

## Important APIs/Data Structures
Important functions are `nvkm_i2c_aux_i2c_xfer`, `nvkm_i2c_aux_i2c_func`, `nvkm_i2c_aux_monitor`, `nvkm_i2c_aux_acquire`, `nvkm_i2c_aux_release`, `nvkm_i2c_aux_lnk_ctl`, `nvkm_i2c_aux_ctor`, `nvkm_i2c_aux_new_`, `nvkm_i2c_aux_del`, `nvkm_i2c_aux_init`, and `nvkm_i2c_aux_fini`. The key data object is `struct nvkm_i2c_aux` with an `i2c_adapter` bridge.

## Control Flow
AUX users acquire the pad in AUX mode, submit native AUX or I2C-over-AUX messages through the function table, optionally toggle monitoring/link-control hooks, and release the pad. Init/fini register and unregister the Linux I2C adapter wrapper around the AUX channel.

## Dependencies
Depends on `auxch.h`, `pad.h`, Linux string helpers, and generation-specific AUX xfer implementations.

## Integration Points
Base I2C discovery creates AUX objects from BIOS DCB entries; display code later finds them by ID for DP AUX, EDID, DPCD, HPD, and link control operations.

## Risks
AUX retry and status handling must map firmware/hardware replies correctly to Linux I2C semantics. Incorrect pad mode changes can conflict with GPIO/I2C users on shared pads.

## Test/Build Signals
Runtime signals include registered AUX I2C adapters, successful DPCD/EDID reads, HPD event delivery, and no stuck pad locks during display probing.
