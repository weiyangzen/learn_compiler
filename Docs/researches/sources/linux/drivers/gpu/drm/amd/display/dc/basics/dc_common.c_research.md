# Research: sources/linux/drivers/gpu/drm/amd/display/dc/basics/dc_common.c

## Purpose

`dc_common.c` provides small shared helpers for AMD display core code. In this subset, it classifies output color spaces, determines whether linked pipe trees have visible plane state, and builds prescale register parameters for a plane.

## Important APIs/Data Structures

- `is_rgb_cspace(enum dc_color_space output_color_space)` returns whether a color space is RGB rather than YCbCr.
- `is_lower_pipe_tree_visible(struct pipe_ctx *pipe_ctx)` checks the current pipe and recursively follows `bottom_pipe`.
- `is_upper_pipe_tree_visible(struct pipe_ctx *pipe_ctx)` checks the current pipe and recursively follows `top_pipe`.
- `is_pipe_tree_visible(struct pipe_ctx *pipe_ctx)` checks the current pipe, then both upper and lower linked pipe directions.
- `build_prescale_params(struct dc_bias_and_scale *bias_and_scale, const struct dc_plane_state *plane_state)` sets RGB prescale factors based on video-plane coefficient reduction or defaults to unity scale.
- Important structures and enums come from `core_types.h`, including `struct pipe_ctx`, `struct dc_plane_state`, `struct dc_bias_and_scale`, `enum dc_color_space`, and surface pixel format constants.

## Control Flow

`is_rgb_cspace()` is a switch over known color-space enum values. RGB spaces return true, YCbCr spaces return false, and the default path calls `BREAK_TO_DEBUGGER()` before returning false.

The pipe visibility helpers perform recursive linked-list/tree traversal. Each helper checks whether the current pipe has a visible `plane_state`. The lower and upper variants then recurse only in their respective directions. The combined helper checks the current pipe, then delegates to upper and lower traversal when links exist.

`build_prescale_params()` checks whether the plane format is a valid video format, whether input CSC adjustment is enabled, and whether `coeff_reduction_factor` is nonzero. If so, it multiplies the factor by `256/255`, converts it to a 2.13 fixed-point register field with `fixed_point_to_int_frac()`, and applies the same scale to blue, red, and green. Otherwise all three scales are set to `0x2000`, the 2.13 representation of 1.0.

## Dependencies

- Includes `core_types.h` for display core structures, enums, format constants, and debug support.
- Includes `dc_common.h` for matching declarations.
- Includes `basics/conversion.h` for `fixed_point_to_int_frac()`.
- Uses fixed-point helpers `dc_fixpt_mul()` and `dc_fixpt_from_fraction()` and the raw `value` member of `coeff_reduction_factor`.
- Depends on the pipe graph using `top_pipe` and `bottom_pipe` links without cycles.

## Integration Points

Color-space classification can be used by output color management, CSC setup, and hardware programming decisions. Pipe visibility helpers support resource and programming paths that need to know whether a pipe split/stack contains any visible plane.

`build_prescale_params()` integrates plane state with hardware bias/scale programming. It bridges `dc_plane_state` color-conversion metadata and the register-ready scale fields in `dc_bias_and_scale`.

## Risks

- The recursive pipe walkers do not detect cycles. A malformed pipe graph could recurse indefinitely.
- The visibility helpers assume the input `pipe_ctx` is non-null.
- New `dc_color_space` enum values must be added to `is_rgb_cspace()` or they will hit the debug break and be treated as non-RGB.
- `build_prescale_params()` assumes non-null `bias_and_scale` and `plane_state`.
- The nonzero check uses the fixed-point raw `.value`; this is efficient but couples the helper to the fixed-point representation.

## Test/Build Signals

Build coverage comes from compiling display core users with `core_types.h`, `dc_common.h`, and `conversion.h`. Useful tests should cover every known color-space enum, pipe trees with current/top/bottom visible and invisible planes, and prescale output for video formats with and without CSC adjustment. Register-level validation should confirm `0x2000` unity scale and expected reduced coefficients.
