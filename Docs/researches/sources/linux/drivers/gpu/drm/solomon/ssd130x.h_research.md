# Research: sources/linux/drivers/gpu/drm/solomon/ssd130x.h

## Purpose
Declares the shared SSD130x DRM core interface used by I2C and SPI bus drivers.

## Important APIs/data structures
Defines SSD13XX command/data control bytes, family and variant enums, `ssd130x_deviceinfo`, and `ssd130x_device`. Declares `ssd130x_variants`, `ssd130x_probe()`, `ssd130x_remove()`, and `ssd130x_shutdown()`.

## Control flow
Bus drivers include this header, use match data from `ssd130x_variants`, build a regmap, and hand control to the shared core. The core fills the device structure with DRM objects, resources, parsed properties, cached ranges, and display dimensions.

## Dependencies
Includes DRM connector/CRTC/driver/encoder headers and Linux regmap.

## Integration points
This header is the ABI between `ssd130x.c` and the transport modules. Variant IDs bind OF/SPI matches to family-specific behavior.

## Risks
The single `ssd130x_device` structure covers monochrome, grayscale, and color families, so fields must remain meaningful across all selected helper paths. Cached address ranges must be initialized coherently by the core before update optimization.

## Test/build signals
Compile coverage comes from all Solomon objects. Link validation requires exported core symbols and namespace imports in the bus modules.
