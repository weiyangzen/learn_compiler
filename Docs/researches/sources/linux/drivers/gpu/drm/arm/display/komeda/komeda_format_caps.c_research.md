# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_format_caps.c

## Purpose
This file implements lookup and filtering of Komeda format capabilities, including AFBC modifier support and per-layer format lists for DRM plane creation.

## Important APIs/data structures
Exported APIs are `komeda_get_format_caps()`, `komeda_get_afbc_format_bpp()`, `komeda_format_mod_supported()`, `komeda_get_layer_fourcc_list()`, and `komeda_put_fourcc_list()`. `komeda_supported_modifiers[]` advertises supported AFBC and linear modifiers.

## Control flow
Format lookup scans a chip-provided table for matching fourcc and either linear support or compatible AFBC layout/features. Modifier support then checks layer type and optional chip-specific callback. Plane creation asks for a deduplicated fourcc list per layer type, and framebuffer creation stores the selected caps in `komeda_fb`.

## Dependencies
It depends on `komeda_format_caps.h`, AFBC DRM modifier definitions, Linux allocation, and `malidp_utils.h` bit predicates.

## Integration points
D71 initializes the format table; framebuffer creation validates mode commands through it; plane initialization advertises lists/modifiers; layer validation rechecks format/modifier/rotation support.

## Risks
The lookup accepts AFBC features when requested bits are included in supported features, so table entries must be precise. Fourcc deduplication assumes `n` can be zero when scanning backwards. Modifier arrays must stay terminated by `DRM_FORMAT_MOD_INVALID`.

## Test/build signals
Signals include DRM plane format/modifier enumeration, framebuffer creation success/failure for linear and AFBC buffers, and atomic rejection of unsupported layer/rotation/modifier combinations.
