# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/pad.c

## Purpose
Implements generic I2C pad ownership and mode management used to arbitrate shared hardware pads between I2C, AUX, and off states.

## Important APIs/Data Structures
Exports `nvkm_i2c_pad_mode`, `nvkm_i2c_pad_acquire`, `nvkm_i2c_pad_release`, `nvkm_i2c_pad_init`, `nvkm_i2c_pad_fini`, `nvkm_i2c_pad_del`, `nvkm_i2c_pad_ctor`, and `nvkm_i2c_pad_new_`. Internal `nvkm_i2c_pad_mode_locked` calls the generation mode hook while holding the lock.

## Control Flow
Consumers acquire a pad in a requested mode, the pad function table programs hardware mode, users perform transfers, and release returns the pad to off mode. Init/fini move pads through lifecycle state and deletion removes list ownership.

## Dependencies
Depends on `pad.h`, mutex/list infrastructure, and generation-specific pad function tables.

## Integration Points
Every bus and AUX object is rooted in a pad. Base discovery creates pads first, then attaches bus/AUX children.

## Risks
Pad lock correctness is critical. Forgetting to release a pad blocks shared use; wrong mode programming can break either I2C or AUX on hybrid pads.

## Test/Build Signals
Runtime signs include no pad acquisition errors, working transfers on shared pads, and clean teardown without list or lock warnings.
