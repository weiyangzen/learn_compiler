# Research: sources/linux/drivers/gpu/drm/i915/display/intel_link_bw.h

## Purpose
Declares the atomic link bandwidth limiting API and its per-transaction limits structure.

## Important APIs and Data Structures
Defines `struct intel_link_bw_limits` with `link_dsc_pipes`, `bpp_limit_reached_pipes`, and `max_bpp_x16[I915_MAX_PIPES]`. Declares link limit initialization, BPP reduction, pipe BPP computation, minimum-limit setting, atomic check, and connector debugfs registration.

## Control Flow
Atomic check users initialize limits, compute CRTC states, call shared link checks, and if limits change, retry with narrower `max_bpp_x16` or DSC flags.

## Dependencies
Includes Linux types and `intel_display_limits.h` for `I915_MAX_PIPES`. Forward-declares atomic, connector, and CRTC state structures.

## Integration Points
Consumed by DP, MST, FDI, and connector debugfs setup code.

## Risks
The Q4 fixed-point BPP convention is documented only by comment, so callers must not pass integer BPP values directly.

## Test and Build Signals
Compile users across DP/eDP/HDMI/FDI paths and test atomic fallback retries where `intel_link_bw_limits` persists across recomputation.
