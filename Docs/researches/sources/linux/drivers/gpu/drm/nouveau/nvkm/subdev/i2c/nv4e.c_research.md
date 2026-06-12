# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/nv4e.c

## Purpose
Provides the NV4E-generation I2C subdev descriptor, selecting NV4E pads and buses for BIOS-described CCB entries.

## Important APIs/Data Structures
Defines a `struct nvkm_i2c_func` and constructor using `nv4e_i2c_pad_new` and `nv4e_i2c_bus_new` paths.

## Control Flow
The base constructor handles BIOS parsing and calls the generation hooks specified here. Runtime transfers are then handled by generic bus and bit-bang layers.

## Dependencies
Depends on `priv.h`, `pad.h`, and NV4E pad/bus implementation files.

## Integration Points
Used by device initialization for NV4E-class GPUs to provide display DDC access.

## Risks
A small descriptor mistake removes or misconfigures all I2C buses for the generation. Lack of AUX hooks must match hardware capability.

## Test/Build Signals
Successful build and working EDID/DDC on NV4E boards are the primary signals.
