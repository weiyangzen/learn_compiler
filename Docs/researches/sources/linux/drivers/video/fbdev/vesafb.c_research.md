# Research: sources/linux/drivers/video/fbdev/vesafb.c

## Purpose
`vesafb.c` implements the simple VESA linear framebuffer driver for graphics modes already selected by firmware or early boot code. It does not perform arbitrary VBE mode switching; it consumes `screen_info`, maps the linear framebuffer, provides fbdev access, optional protected-mode-interface panning/palette updates on i386, and resource cleanup.

## Important APIs/data structures
`struct vesafb_par` stores a 256-entry pseudo palette, LFB base/size, write-combining cookie, and optional VGA I/O resource. Static `vesafb_defined` and `vesafb_fix` are populated from boot `screen_info`. `vesafb_ops` supplies default I/O-memory fbdev operations, destroy, colormap, and optional pan-display callbacks.

Important helpers include `vesafb_setup()` for boot options, `vesafb_probe()` for screen-info validation and framebuffer registration, `vesa_setpalette()` for VGA DAC or PMI palette writes, `vesafb_pan_display()` for PMI display-start changes, and `vesafb_destroy()` for final fbdev cleanup.

## Control flow
The platform driver binds to `vesa-framebuffer`. Probe duplicates the platform `sysfb_display_info` screen info, parses `video=vesafb:` options, rejects non-VESA-LFB modes, derives geometry, line length, visual type, memory sizes, and color bitfields, reserves the LFB, allocates `fb_info`, initializes PMI hooks if available, chooses scrolling mode, maps memory with `ioremap_wc()` when write combining is requested, allocates the colormap, acquires the aperture, registers the framebuffer, and leaves final cleanup to `fb_destroy`.

Panning only exists when `ypan` survived PMI and memory checks. Palette writes in 8bpp prefer VGA DAC registers when the mode is VGA-compatible, otherwise may use i386 PMI if enabled. Truecolor modes update only the pseudo palette.

## Dependencies
The file depends on sysfb platform data, `screen_info` VESA LFB fields, fbdev core, aperture ownership helpers, architecture write-combining APIs, VGA I/O ports, and i386 inline assembly for PMI. It uses `fb_get_options("vesafb")` for built-in/module configuration.

## Integration points
`vesafb` competes with other firmware framebuffer drivers through `devm_aperture_acquire_for_platform_device()`. It integrates with fbcon as a generic packed-pixel framebuffer and with boot firmware through `orig_video_isVGA == VIDEO_TYPE_VLFB`, LFB geometry, color masks, and optional `vesapm_seg/off`.

## Risks
The driver cannot set new VBE modes, so it is limited to the boot-selected mode. PMI is i386-only and disabled when the reported segment looks invalid or memory requests are present. Resource reservation failures for video memory are intentionally nonfatal in one path, which can coexist with firmware quirks but complicates ownership assumptions. The option parser contains a duplicated `if (! strcmp(this_opt, "inverse"))` line. Incorrect `vram_total`/`vram_remap` overrides can reduce usable virtual height or map more firmware memory than expected.

## Test/build signals
Build coverage requires fbdev, sysfb, and platform-driver support, with PMI code only on i386. Runtime signals include binding to `vesa-framebuffer`, logging mode/linelength/pages, successful LFB mapping, registered `VESA VGA` fbdev, correct cmap behavior in 8bpp, panning when `ypan`/`ywrap` are available, and clean release of write-combining, regions, cmap, and mapping through `vesafb_destroy()`.
