# Research: sources/linux/drivers/video/fbdev/geode/gx1fb_core.c

## Purpose
This file is the fbdev PCI driver for the AMD Geode GX1 display path. It owns framebuffer registration, mode validation, PCI/resource mapping, option parsing, colormap handling, and delegation to the GX1 display-controller and CS5530 video-output helpers.

## Important APIs/data structures
- `gx1_modedb[]` lists the supported VESA-style modes up to 1280x1024.
- `gx1_line_delta()` rounds framebuffer stride to the GX1-supported 1024/2048/4096-byte buckets.
- `gx1fb_check_var()`, `gx1fb_set_par()`, `gx1fb_setcolreg()`, and `gx1fb_blank()` implement the fbdev callbacks in `gx1fb_ops`.
- `gx1fb_init_fbinfo()` allocates `struct fb_info` plus `struct geodefb_par` and a 16-entry pseudo palette.
- `gx1fb_map_video_memory()` maps the CS5530 video registers, the GX1 display controller registers, and framebuffer memory.
- The private state is `struct geodefb_par` from `geodefb.h`; this driver fills `dc_ops` with `gx1_dc_ops` and `vid_ops` with `cs5530_vid_ops`.

## Control flow
`gx1fb_init()` rejects disabled fb modesetting, parses boot options in built-in mode, and registers `gx1fb_driver`. PCI probe removes conflicting apertures, allocates and initializes `fb_info`, assigns operation tables, maps hardware resources, chooses a mode with `fb_find_mode()`, clears VRAM, validates/programs the mode, then registers the framebuffer. Runtime fbdev calls validate bpp and memory, set visual/stride, update the hardware through `par->dc_ops->set_mode()`, program truecolor pseudo-palette or hardware palette, and blank through `par->vid_ops`. Remove unregisters the framebuffer and releases mapped resources.

## Dependencies
The driver depends on PCI, fbdev, aperture conflict removal, ioremap/requested memory regions, and Geode helper headers `geodefb.h`, `display_gx1.h`, and `video_cs5530.h`. It calls GX1-specific helpers such as `gx1_gx_base()` and `gx1_frame_buffer_size()` from the display-controller side, and uses CS5530 video operations for output clocking/blanking.

## Integration points
The PCI ID table matches the Cyrix 5530 video device with display class filtering. Module/boot parameters are `mode`, `crt`, and `panel`; `panel` constrains mode validation and enables flat-panel behavior in the video helper. fbdev integrates through `register_framebuffer()`, `FB_DEFAULT_IOMEM_OPS`, `fb_alloc_cmap()`, and `fb_find_mode()`.

## Risks
Error unwind uses several hand-coded release paths and has fragile resource-index assumptions around PCI regions. `parse_panel_option()` assumes an `<x>x<y>`-like string and uses `s + 1` without checking the separator. Mode timing validation is explicitly absent. The driver only supports 8 and 16 bpp, and stride rounding can reject modes that nominally fit by visible resolution but exceed rounded framebuffer storage.

## Test/build signals
Build coverage requires `gx1fb_core.c` together with the Geode GX1 display and CS5530 video helper objects. Runtime smoke signals are successful PCI bind, a log reporting KiB of video memory, successful `fb_find_mode()`, framebuffer registration, palette updates in 8 bpp, and blank/unblank transitions through the CS5530 path.
