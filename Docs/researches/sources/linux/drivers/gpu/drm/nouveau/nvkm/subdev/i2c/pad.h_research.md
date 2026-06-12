# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/pad.h

## Purpose
Declares the I2C pad abstraction, pad ID namespaces, pad modes, factory hooks, and logging macros used by bus and AUX construction.

## Important APIs/Data Structures
Defines `struct nvkm_i2c_pad`, `NVKM_I2C_PAD_HYBRID`, `NVKM_I2C_PAD_CCB`, `NVKM_I2C_PAD_EXT`, `enum nvkm_i2c_pad_mode`, and `struct nvkm_i2c_pad_func`. The function table includes mode/init/fini hooks and child constructors for NV04, NV4E/NVIO/PMGR buses and AUX channels.

## Control Flow
No executable flow. Generation-specific pad files fill `nvkm_i2c_pad_func`; base discovery uses the constructors to build child buses/AUX channels; generic pad code uses mode hooks during acquire/release.

## Dependencies
Includes `priv.h`, so pads are anchored to `struct nvkm_i2c` and its subdev/device.

## Integration Points
Common header for all pad, bus, AUX, and external-bridge code in the I2C subdev.

## Risks
ID namespace macros must not collide because base discovery uses them for reuse. Function-table hook semantics must remain stable across all generations.

## Test/Build Signals
Compilation of all pad implementations validates the interface. Runtime signal is correct pad reuse for shared BIOS entries and external bridge pads.
