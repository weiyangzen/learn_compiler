# Research: sources/linux/drivers/gpu/drm/kmb/kmb_plane.c

## Purpose
This file implements Keem Bay DRM plane creation, atomic validation, pixel-format translation, DMA programming, CSC, alpha/blend configuration, and deferred disable.

## Important APIs/Data Structures
Static format arrays split video-layer formats with planar support from graphics-layer packed formats. `layer_irqs` maps layers to LCD interrupt groups. Helpers include `check_pixel_format`, `get_pixel_format`, `get_bits_per_pixel`, `config_csc`, and `kmb_plane_set_alpha`. DRM callbacks are collected in `kmb_plane_helper_funcs` and `kmb_plane_funcs`. Public APIs are `kmb_plane_init` and `kmb_plane_destroy`.

## Control Flow
Plane init allocates up to `KMB_MAX_PLANES`, creates a primary plane for layer 0 and overlays for later layers, assigns format lists, alpha/blend/zpos properties, and helper callbacks, then disables pipeline DMA before layer setup. Atomic check enforces supported formats, fixed initial format/dimensions after first configuration, framebuffer size bounds, no scaling, and positioning rules. Atomic update aborts during underflow recovery, writes DMA lengths/strides/start addresses, handles planar Cb/Cr ordering, writes layer geometry, enables CSC for planar input, applies alpha config, updates LCD control blending/layer bits/output format, enables pipeline DMA and layer DMA, caches initial display config, and enables EOF/DMA error IRQs. Atomic disable marks the layer for EOF-time disable by the main IRQ handler.

## Dependencies
It depends on DRM atomic, framebuffer DMA helpers, format info, blend helpers, managed allocation, and KMB register/private headers.

## Integration Points
`kmb_crtc.c` uses the primary plane returned by `kmb_plane_init`. `kmb_drv.c` inspects `plane_status` on EOF IRQ to safely disable layer DMA and handles underflow recovery that can block plane updates.

## Risks
Changing pixel format or dimensions after initial setup is forbidden by software due to hardware limits. Only two planes are initialized despite four hardware layers being partially represented. Planar stride programming uses width and cpp assumptions that may not match all subsampled layouts. Underflow recovery skips updates while flags are set.

## Test/Build Signals
Build validates DRM plane helper integration. Runtime signals include plane property creation, accepted/rejected atomic commits, correct RGB/YUV display, alpha blending, EOF-triggered disable, and DMA error handling.
