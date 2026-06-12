# Research: sources/linux/drivers/video/fbdev/vfb.c

## Purpose
`vfb.c` implements the virtual framebuffer driver backed by vmalloc memory rather than display hardware. It is useful for fbdev testing, headless environments, and exercising fbdev drawing/mmap paths without a physical adapter.

## Important APIs/data structures
The driver exposes module parameters `videomemorysize`, `mode_option`, and `vfb_enable`. Static `vfb_fix` describes a packed-pixel software framebuffer with x/y panning and wrapping. `vfb_ops` supplies sysmem read/write/draw helpers plus `fb_check_var`, `fb_set_par`, `fb_setcolreg`, `fb_pan_display`, and custom `fb_mmap`.

`get_line_length()` aligns scanlines to 32 bits. `vfb_check_var()` normalizes resolution, virtual size, bpp, memory limits, and channel layouts. `vfb_set_par()` chooses `fix.visual` and line length. `vfb_mmap()` remaps vmalloc-backed memory to userspace with decrypted page protection.

## Control flow
For built-in use, `vfb_setup()` enables the driver only when `video=vfb:` options are provided and handles `disable` or mode strings. Module init exits with `-ENXIO` unless `vfb_enable` is true, registers a platform driver, allocates a synthetic `vfb` device, and triggers probe. Probe allocates page-aligned `vmalloc_32_user()` memory, allocates `fb_info` with pseudo-palette storage, finds a usable video mode, fills `fix`, allocates a 256-entry cmap, registers the framebuffer, and calls `vfb_set_par()`.

Mode validation rounds bpp to 1/8/16/24/32, grows virtual dimensions to fit offsets, rejects configurations exceeding `videomemorysize`, and fills canonical RGB(A) bitfields. Panning validates either normal viewport bounds or y-wrap semantics before updating offsets.

## Dependencies
The file depends on fbdev core, platform-device infrastructure, vmalloc memory management, default sysmem fb helpers, and mode database helpers through `fb_find_mode()`. It has no hardware, firmware, or architecture-specific register dependencies.

## Integration points
The driver integrates as a synthetic platform framebuffer named `vfb`, visible to fbcon and userspace tools exactly like hardware fbdev. Its mmap path is an integration point for applications that expect `/dev/fb*` memory mapping. The enable-by-option behavior avoids creating a virtual display unless explicitly requested.

## Risks
Memory size is user-controlled and can reject common modes when too small or consume significant vmalloc space when too large. The driver sets `info->par = NULL` after using allocation space as the pseudo palette, so future changes must preserve that layout. `vfb_remove()` handles cleanup only if `platform_get_drvdata()` returns info. Color handling intentionally does not program hardware, so directcolor comments describe semantics rather than device behavior.

## Test/build signals
Build coverage requires `CONFIG_FB_VFB`. Runtime signals include `video=vfb:` or `vfb_enable=1`, successful allocation of configured memory, `Virtual frame buffer device` log, accepted mode strings such as `640x480-8@60`, working sysmem drawing operations, successful mmap of the vmalloc buffer, panning/ywrap validation, and clean module unload freeing cmap, fb_info, platform device, and vmalloc memory.
