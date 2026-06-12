# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-osd.c

## Purpose
`vivid-osd.c` implements an optional framebuffer-backed OSD/overlay surface used by vivid output overlay tests. It allocates a 16-bit framebuffer, registers a Linux framebuffer device, supports basic fb operations, and provides clearing/deinit helpers.

## Important APIs/Data Structures
Public functions are `vivid_fb_init()`, `vivid_fb_deinit()`, `vivid_fb_clear()`, and `vivid_fb_green_bits()`. Static APIs include framebuffer operation callbacks such as `vivid_fb_check_var()`, `vivid_fb_set_par()`, `vivid_fb_setcolreg()`, `vivid_fb_ioctl()`, and `vivid_fb_blank()`. Key structures are `struct fb_info`, `struct fb_var_screeninfo`, `struct fb_fix_screeninfo`, `struct fb_ops`, and vivid framebuffer fields in `struct vivid_dev`.

## Control Flow
Initialization allocates a fixed 720x576x16-bit buffer, maps its physical address, initializes fb var/fix/info data, allocates colormap and pseudo-palette, fills the buffer with color bars, registers the framebuffer, and sets parameters. Clear fills a checker/color pattern using RGB555 or RGB565 tables. Deinit unregisters the framebuffer and frees palette, colormap, and backing memory.

## Dependencies
It depends on Linux framebuffer APIs, V4L2 device/control/event/common includes, vb2 vmalloc, and vivid core state.

## Integration Points
`vivid-ctrls.c` exposes a clear-framebuffer button. `vivid-kthread-cap.c` uses `dev->video_vbase`, display size, stride, chromakey, and alpha behavior when blending output overlay into looped capture.

## Risks
Framebuffer support is conditional through `CONFIG_VIDEO_VIVID_OSD` in the header, but this file assumes the real implementation is compiled only when enabled. Mode handling is deliberately narrow: 16 bpp only, fixed maximum dimensions, and no real blanking/panning. Allocation failure after colormap allocation relies on release cleanup.

## Test/Build Signals
Build signals include framebuffer API drift and missing `FB_DEFAULT_IOMEM_OPS`. Runtime signals are `/dev/fb*` registration logs, successful clear control behavior, RGB555/RGB565 palette correctness, and overlay visibility during loopback tests.
