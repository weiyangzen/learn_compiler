# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_encoder.h

## Purpose
This header declares the minimal OMAP encoder initialization API.

## Important APIs/Data Structures
It forward-declares `struct drm_device`, `struct drm_encoder`, and `struct omap_dss_device`, and declares `omap_encoder_init()`.

## Control Flow
There is no executable flow. Callers allocate an encoder for a DSS output by calling `omap_encoder_init()` during modeset setup.

## Dependencies
The header intentionally has minimal dependencies through forward declarations. Implementation details live in `omap_encoder.c`.

## Integration Points
`omap_drv.c` uses `omap_encoder_init()` while creating display pipelines. The returned DRM encoder is then attached to the output bridge chain and connector.

## Risks
The only API can return `NULL` on allocation/init failure, so callers must handle failure. Any future encoder state additions must remain hidden in the implementation or be reflected through new APIs.

## Test/Build Signals
Build signal is successful inclusion from driver setup code. Runtime signal is successful encoder creation for each connected DSS output.
