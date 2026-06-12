# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_formats.h

## Purpose
`dpu_formats.h` declares DPU format layout helpers and provides a small inline format-support lookup routine. It is the public header for code that needs to validate fourcc support or translate a DRM framebuffer into a `dpu_hw_fmt_layout`.

## Important APIs/Data Structures
`dpu_find_format()` scans a supported-format array for a DRM fourcc. `dpu_format_populate_plane_sizes()` fills non-address layout fields, while `dpu_format_populate_addrs()` fills IOVA addresses. The header exposes `struct drm_framebuffer` and `struct dpu_hw_fmt_layout` usage through included DRM/MSM/DPU hardware headers.

## Control Flow
The inline lookup is a simple bounded linear scan over `supported_formats` using `num_formats`. The two declared population functions are implemented in `dpu_formats.c` and are expected to be called after a framebuffer and MSM format are available.

## Dependencies
The header includes DRM fourcc definitions, MSM GEM support, and DPU HW MDSS definitions. Its declarations assume callers have valid DRM framebuffer objects and that MSM framebuffer helpers can resolve format and IOVA data.

## Integration Points
Catalog format arrays use `dpu_find_format()` semantics to check whether a pipe or writeback block supports a requested format. Writeback and likely plane setup paths include this header to compute hardware layout before programming fetch or output addresses.

## Risks
`dpu_find_format()` returns false for a NULL supported-format pointer only if `num_formats` is zero; otherwise a NULL pointer would be dereferenced. Callers must pass consistent array/count pairs. The declared layout helpers can fail for invalid dimensions or pitches, so callers need to handle errors before programming hardware.

## Test/Build Signals
Compilation catches signature mismatches with `dpu_formats.c`. Runtime validation is indirect through format acceptance/rejection, successful framebuffer layout population, and absence of pitch/dimension errors during scanout or writeback.
