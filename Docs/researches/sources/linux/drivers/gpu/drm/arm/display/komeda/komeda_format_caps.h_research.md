# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_format_caps.h

## Purpose
This header defines Komeda-specific pixel format capability structures, layer type flags, AFBC helper macros, and format validation APIs.

## Important APIs/data structures
`struct komeda_format_caps` records hardware format ID, DRM fourcc, supported layer types, supported rotations, AFBC layouts, and AFBC feature bits. `struct komeda_format_caps_table` stores the chip table and optional chip-specific validation callback. Constants define rich/simple/writeback layer support and AFBC alignment requirements.

## Control flow
There is no direct control flow. Callers use the declarations to query format caps while creating framebuffers, initializing planes, and validating atomic state.

## Dependencies
It depends on DRM fourcc and AFBC modifier definitions from UAPI and DRM headers.

## Integration points
D71 populates `komeda_format_caps_table`. `komeda_framebuffer.c`, `komeda_plane.c`, and `komeda_pipeline_state.c` consume the table to enforce hardware format limits.

## Risks
The hardware `hw_id` stored here is written directly to layer registers. AFBC alignment constants drive buffer-size validation and must match the hardware decoder.

## Test/build signals
Build validates declarations against all format users. Runtime signals include correct plane format exposure, AFBC buffer acceptance/rejection, and correct hardware layer format programming.
