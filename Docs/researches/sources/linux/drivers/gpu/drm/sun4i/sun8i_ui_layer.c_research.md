# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_ui_layer.c

## Purpose
This file implements DRM primary/overlay plane support for Allwinner UI layers, which handle RGB framebuffer scanout in the sun8i mixer pipeline.

## Important APIs/Data Structures
The exported initializer is `sun8i_ui_layer_init_one()`, returning a configured `struct sun8i_layer`. Plane helper callbacks are `sun8i_ui_layer_atomic_check()` and `sun8i_ui_layer_atomic_update()`. Local helpers update layer attributes, coordinates/scaler state, and buffer addresses. The accepted formats are RGB-only DRM fourccs with linear modifiers.

## Control Flow
Atomic check validates that the requested DRM format maps to mixer hardware and rejects YUV. It enables scaling limits only when `cfg->scaler_mask` contains the layer channel. Atomic update disables the hardware layer when invisible or detached; otherwise it writes attributes, computes source/destination sizes and fractional phases, selects the UI scaler or DE33 VI scaler path, and writes pitch and DMA address registers.

## Dependencies
This file depends on DRM atomic helpers, DMA framebuffer helpers, GEM DMA helpers, mixer format conversion, `sun8i_ui_scaler`, and `sun8i_vi_scaler` for DE33. It also depends on `sun8i_mixer.h` and `struct sun8i_layer_cfg` for channel base and hardware generation metadata.

## Integration Points
The mixer layer initialization code calls `sun8i_ui_layer_init_one()` to allocate planes and install alpha/zpos properties. During atomic commits, DRM invokes the helper callbacks to program mixer channel registers. DE33 integration is notable because UI layers use the VI scaler implementation for scaling.

## Risks
Scaling decisions depend on fixed-point DRM source rectangles; incorrect phase or scale conversion can produce shifted or blurred output. DE33 using the VI scaler for UI layers is an integration trap. The update path assumes `state->fb` is present for visible planes and that `sun8i_mixer_drm_format_to_hw()` succeeds after atomic check.

## Test/Build Signals
Build signals are successful compilation with DRM helper APIs and sun8i scaler headers. Runtime validation should exercise visible/invisible plane transitions, alpha property behavior, RGB formats, linear modifiers, scaling, fractional source offsets, and DE33 versus older DE scaler paths.
