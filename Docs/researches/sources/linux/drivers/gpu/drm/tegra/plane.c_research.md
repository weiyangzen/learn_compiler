# Research: sources/linux/drivers/gpu/drm/tegra/plane.c

## Purpose
`plane.c` implements common Tegra DRM plane state management, framebuffer pinning, tiling/modifier support checks, bandwidth estimation, format conversion, legacy transparency/blending state, and interconnect path setup.

## Important APIs/data structures
It exports `tegra_plane_funcs`, `tegra_plane_prepare_fb()`, `tegra_plane_cleanup_fb()`, `tegra_plane_state_add()`, `tegra_plane_format()`, `tegra_plane_format_is_indexed()`, `tegra_plane_format_is_yuv()`, `tegra_plane_setup_legacy_state()`, and `tegra_plane_interconnect_init()`. The main local state is `struct tegra_plane_state`, which extends DRM plane state with host1x mappings, IOVAs, tiling, hardware format, swap mode, reflection flags, legacy blending, opacity, and bandwidth numbers.

## Control flow
Plane reset initializes zpos and invalid IOVAs. Duplicate state copies Tegra-specific fields but resets live mappings. `prepare_fb()` first uses DRM GEM helpers and then pins each framebuffer BO through host1x; cleanup unpins. Atomic state add gets the CRTC state, runs helper clipping/visibility checks, calculates memory bandwidth, and marks the window activation bit. Format helpers convert DRM fourcc values to Tegra window color-depth and byte-swap settings. Legacy setup maps opaque formats to alpha-capable equivalents and updates sibling blending state when zpos/transparency changes.

## Dependencies
The file depends on DRM atomic/GEM helpers, host1x BO pinning, Tegra framebuffer/GEM helpers, Tegra DC register definitions, DMA mapping constants, and Linux interconnect APIs.

## Integration points
Legacy display controller and display hub plane implementations call these helpers during atomic check/update/prepare/cleanup. Interconnect paths are acquired per plane for memory bandwidth voting. `fb.c` supplies tiling and BO access.

## Risks
Pinned mappings must be cleaned exactly once; duplicated states intentionally clear mapping pointers to avoid stale unpins. Display scanout without a client group rejects multi-chunk mappings because contiguous IOVA is required. Format support is hardware-specific and must stay synchronized with plane initialization. Legacy transparency forces sibling planes into the same atomic commit, increasing failure surface.

## Test/build signals
Useful signals include atomic commits with RGB/YUV formats, prepare/cleanup under IOMMU and non-IOMMU modes, rejected discontiguous scanout, correct zpos blending on legacy planes, and interconnect acquisition for each supported window.
