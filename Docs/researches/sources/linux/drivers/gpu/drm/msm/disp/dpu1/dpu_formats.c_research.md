# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_formats.c

## Purpose
`dpu_formats.c` computes DPU hardware framebuffer layouts from DRM framebuffers and MSM format descriptors. It fills plane pitches, sizes, total size, and hardware plane addresses for linear, tiled, and UBWC buffers.

## Important APIs/Data Structures
The exported APIs are `dpu_format_populate_plane_sizes()` and `dpu_format_populate_addrs()`. Internal helpers include `_dpu_get_v_h_subsample_rate()`, `_dpu_format_populate_plane_sizes_ubwc()`, `_dpu_format_populate_plane_sizes_linear()`, `_dpu_format_populate_addrs_ubwc()`, and `_dpu_format_populate_addrs_linear()`. The target data structure is `struct dpu_hw_fmt_layout`.

## Control Flow
Plane-size population validates input pointers and DPU maximum image dimensions, clears the layout, sets width/height/plane count, then dispatches to UBWC/tile or linear calculations. Linear layout validates chroma subsampling divisibility, computes plane sizes for interleaved, pseudo-planar, and planar formats, and accepts user pitches only when they meet minimum requirements. Address population dispatches by format class; UBWC remaps memory order into DPU plane order, while linear formats directly use `msm_framebuffer_iova()` per plane.

## Dependencies
The code depends on DRM framebuffer metadata, MSM format flags/macros (`MSM_FORMAT_IS_UBWC`, `MSM_FORMAT_IS_YUV`, `MSM_FORMAT_IS_DX`, `MSM_FORMAT_IS_TILE`), `msm_framebuffer_format()`, `msm_framebuffer_iova()`, and DPU catalog image dimension limits.

## Integration Points
Writeback preparation uses these helpers to program WB destination layout. Plane/SSPP programming elsewhere can use the same layout contract. The DPU hardware layout intentionally differs from uAPI order for UBWC metadata and bitstream planes, so this file is the translation point between DRM framebuffer layout and DPU register programming.

## Risks
UBWC stride and scanline alignment rules are hard-coded and must match hardware format specifications. Linear YUV dimensions must be divisible by chroma subsampling or the function fails. The RGB UBWC path increments `num_planes` for metadata because uAPI leaves plane 1 empty and uses plane 2 as metadata; consumers must honor that convention.

## Test/Build Signals
Build validates format macro availability. Runtime signals include successful framebuffer preparation for linear and UBWC writeback/scanout paths, no pitch mismatch errors, no range errors for supported dimensions, and correct captured/output images for NV12, P010/DX, RGB UBWC, and planar formats.
