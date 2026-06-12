# Research: sources/linux/drivers/gpu/drm/tilcdc/tilcdc_encoder.h

## Purpose
Declares the tilcdc encoder creation function.

## Important APIs/Data Structures
The single public API is `tilcdc_encoder_create(struct drm_device *ddev)`.

## Control Flow
No runtime flow exists. The platform probe calls the function after creating the CRTC.

## Dependencies
Relies on `struct drm_device` being declared by includers.

## Integration Points
Links `tilcdc_drv.c` to the encoder/bridge construction in `tilcdc_encoder.c`.

## Risks
The include guard comment names a different legacy symbol, but this is cosmetic. The API exposes no detail about whether a connector was created, so callers must inspect private state.

## Test/Build Signals
Compile validates the declaration. Runtime success appears as a populated `priv->connector`.
