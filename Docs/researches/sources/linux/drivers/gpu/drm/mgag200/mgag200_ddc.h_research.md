# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_ddc.h

## Purpose
`mgag200_ddc.h` declares the mgag200 DDC adapter constructor. It is a small interface separating VGA connector setup from the bit-banged I2C implementation.

## Important APIs/Data Structures
- Forward declarations: `struct i2c_adapter` and `struct mga_device`.
- Public function: `struct i2c_adapter *mgag200_ddc_create(struct mga_device *mdev)`.

## Control Flow
The header has no control flow. Callers request an adapter after core device initialization has populated `mdev->info` and MMIO mappings.

## Dependencies
The declaration depends on `struct mga_device` from `mgag200_drv.h` and Linux I2C adapter type definitions. It avoids including those headers directly by using forward declarations.

## Integration Points
Both VGA output implementations include this header and pass the returned adapter to DRM connector initialization.

## Risks
- The constructor returns either a valid adapter or an `ERR_PTR`, so all callers must check with `IS_ERR()`.
- Callers must initialize device info before creating DDC because the implementation reads per-variant GPIO bits.

## Test/Build Signals
Compile signals include successful inclusion from normal VGA and BMC VGA files. Runtime signals include `mgag200_ddc_create()` returning a valid adapter and EDID helpers using it without probe errors.
