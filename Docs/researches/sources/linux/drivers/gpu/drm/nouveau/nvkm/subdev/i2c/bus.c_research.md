# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bus.c

## Purpose
Provides generic Nouveau I2C bus objects, Linux `i2c_adapter` registration, pad locking, bit-bang adapter callbacks, and bus lifecycle helpers.

## Important APIs/Data Structures
Defines adapter hooks `nvkm_i2c_bus_pre_xfer`, `post_xfer`, `setscl`, `setsda`, `getscl`, `getsda`, `xfer`, and `func`. Exports `nvkm_i2c_bus_ctor`, `nvkm_i2c_bus_new_`, `nvkm_i2c_bus_del`, `nvkm_i2c_bus_init`, `nvkm_i2c_bus_fini`, `nvkm_i2c_bus_acquire`, and `nvkm_i2c_bus_release`.

## Control Flow
Construction binds a bus to a pad and function table. Init registers the Linux adapter. Transfers acquire the pad in I2C mode, call the generation-specific or bit-bang transfer hook, then release the pad. Fini unregisters the adapter and dtor removes the bus from lists.

## Dependencies
Depends on `bus.h`, `pad.h`, Linux I2C core, and optional runtime options for bus behavior.

## Integration Points
Base discovery creates buses through pad factory hooks; display and other subdevs use the registered adapters for DDC and external-device traffic.

## Risks
Adapter lifetime and pad lock ordering are the main risks. A failed post-transfer release can starve AUX or GPIO users sharing the same pad. Incorrect functionality flags mislead Linux I2C clients.

## Test/Build Signals
Runtime validation includes registered I2C adapters, successful EDID reads, proper adapter removal at fini, and no pad acquisition errors under concurrent display probing.
