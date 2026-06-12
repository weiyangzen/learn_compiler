# Research: sources/linux/drivers/gpu/drm/amd/display/dc/basics/dc_common.h

## Purpose

`dc_common.h` declares shared AMD display core helpers implemented in `dc_common.c`. It provides a compact interface for color-space classification, pipe-tree visibility checks, and prescale parameter construction.

## Important APIs/Data Structures

- `is_rgb_cspace(enum dc_color_space output_color_space)` reports whether an output color space is RGB.
- `is_lower_pipe_tree_visible(struct pipe_ctx *pipe_ctx)` checks visibility through the current and lower pipe links.
- `is_upper_pipe_tree_visible(struct pipe_ctx *pipe_ctx)` checks visibility through the current and upper pipe links.
- `is_pipe_tree_visible(struct pipe_ctx *pipe_ctx)` checks visibility across the current pipe plus both linked directions.
- `build_prescale_params(struct dc_bias_and_scale *bias_and_scale, const struct dc_plane_state *plane_state)` fills scale fields for hardware prescale programming.
- The declarations rely on `enum dc_color_space`, `struct pipe_ctx`, `struct dc_bias_and_scale`, and `struct dc_plane_state` from `core_types.h`.

## Control Flow

The header itself has no runtime control flow. It uses an include guard and includes `core_types.h`, then exposes function prototypes for implementation elsewhere.

## Dependencies

- Includes `core_types.h`, which supplies all display core types used in the prototypes.
- Depends on `bool` being available through the included display/kernel headers.
- The implementation dependency is `dc_common.c`; callers linking these functions must include that object.

## Integration Points

This header is the public local API for common display-core helper logic. Any code that needs to classify color spaces, inspect pipe visibility, or derive prescale settings can include this file without including `dc_common.c` directly.

The header sits at a low-level utility boundary. Its functions are likely used by resource management, color pipeline setup, and hardware programming code that already manipulates `core_types.h` structures.

## Risks

- Including `core_types.h` can pull a broad dependency surface into any file that includes `dc_common.h`.
- The prototypes expose raw pointers without documented nullability or ownership rules.
- Any change to these signatures affects all display core users that include this common header.
- The double space in `struct  dc_bias_and_scale` is harmless C syntax but may stand out in style checks.

## Test/Build Signals

Build validation requires this header to compile wherever included and link against `dc_common.c`. Since it contains only declarations, test signals come from implementation tests and from users successfully compiling with the `core_types.h` dependency in scope.
