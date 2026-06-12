# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxgf119.c

## Purpose
Provides the GF119 AUX constructor variant, reusing the generic G94-style constructor with GF119-specific function behavior where required.

## Important APIs/Data Structures
Exports `gf119_i2c_aux_new` and supplies an AUX function table that points at the appropriate transfer and lifecycle operations for GF119 hardware.

## Control Flow
Pad factories call `gf119_i2c_aux_new`, which delegates into the common AUX constructor path and registers the resulting AUX channel on the I2C subdev list.

## Dependencies
Depends on `auxch.h` and the shared AUX implementation patterns from `auxg94.c`.

## Integration Points
Selected by GF119-generation pad constructors for DCB AUX entries and later consumed by display/DP probing.

## Risks
Although small, the file encodes a hardware-generation choice. Binding GF119 channels to the wrong AUX ops can break DPCD reads or HPD completion semantics.

## Test/Build Signals
Build signal is the exported constructor linking through `Kbuild`. Runtime signal is functional DP AUX on GF119-generation GPUs.
