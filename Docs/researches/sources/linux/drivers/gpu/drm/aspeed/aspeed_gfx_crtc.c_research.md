# Research: sources/linux/drivers/gpu/drm/aspeed/aspeed_gfx_crtc.c

## Purpose
`aspeed_gfx_crtc.c` implements the ASPEED GFX simple display pipe: pixel format selection, timing register programming, controller enable/disable, framebuffer address updates, and vblank control.

## Important APIs/Data Structures
- `aspeed_gfx_formats[]` exposes `DRM_FORMAT_XRGB8888` and `DRM_FORMAT_RGB565`.
- `aspeed_gfx_set_pixel_fmt()` maps DRM formats to `CRT_CTRL1` color bits and bytes-per-pixel.
- `aspeed_gfx_crtc_mode_set_nofb()` programs sync polarity, interlace, horizontal/vertical timings, line offset, terminal count, and FIFO thresholds.
- `aspeed_gfx_funcs` provides simple display pipe callbacks.

## Control Flow
Pipe enable programs mode registers, enables DAC/controller bits, and turns vblank on. Pipe update handles pending DRM vblank events and writes the DMA framebuffer address. Disable turns vblank off and disables the controller and DAC route.

## Dependencies
It uses DRM simple-KMS, DMA GEM framebuffer helpers, vblank helpers, MMIO accessors, and SCU regmap updates.

## Integration Points
`aspeed_gfx_create_pipe()` is called by the platform driver after mode config and connector creation, binding this pipe to `priv->connector`.

## Risks
Only two pixel formats are supported. The pixel clock is fixed by hardware assumptions, so unsupported timings may still be exposed by the no-EDID connector. Vblank event handling must hold the DRM event lock correctly.

## Test/Build Signals
Test RGB565/XRGB8888 scanout, framebuffer flips, vblank events, controller disable/enable, and 800x600 timing programming.
