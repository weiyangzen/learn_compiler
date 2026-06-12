# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_pingpong.h

## Purpose
`dpu_hw_pingpong.h` declares the pingpong hardware wrapper used between layer mixer/output paths and interfaces. It exposes TE, autorefresh, dither, and DSC operations through a version-gated ops table.

## Important APIs/Data Structures
`DITHER_MATRIX_SZ` defines the dither matrix length. `struct dpu_hw_dither_cfg` carries component bit depths, temporal enable, flags, and matrix values. `struct dpu_hw_pingpong_ops` defines callbacks for tear-check enable/disable, external TE selection, line count, autorefresh disable, dither, and DSC. `struct dpu_hw_pingpong` holds generic hardware block state, register map, enum index, catalog capabilities, optional merge_3d link, and ops.

## Control Flow
The header itself has no control flow, but establishes optional callback semantics: callers must use only ops initialized for the target MDSS revision.

## Dependencies
It includes `dpu_hw_catalog.h`, `dpu_hw_mdss.h`, and `dpu_hw_util.h`. It forward-declares `struct dpu_hw_merge_3d` for topology linkage.

## Integration Points
Encoder and CRTC paths use pingpong wrappers to configure command-mode timing and post-processing output details. Resource manager/topology code can map pingpong blocks to merge_3d and layer mixer resources.

## Risks
Because many callbacks are hardware-version-specific, callers must check function pointers. Dither bitdepth values must match the implementation's depth map expectations. Misconfigured TE values can cause frame tearing or commit hangs.

## Test/Build Signals
Compile coverage includes constructor declarations and all ops users. Runtime signals include successful command-mode panel operation, line-count readback, dither programming, and DSC setup on supported cores.
