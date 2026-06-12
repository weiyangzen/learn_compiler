# Research: sources/linux/drivers/video/fbdev/core/fb_logo.c

## Purpose
This file prepares and displays Linux boot logos on fbdev framebuffers. It adapts logo palettes to the active visual, handles rotation, centers or repeats logos, and supports optional extra logos.

## Important APIs and Data Structures
Global controls include `fb_center_logo` and `fb_logo_count`. Core APIs are `fb_prepare_logo()` and `fb_show_logo()`, with optional `fb_append_extra_logo()`. Internal `struct logo_data` and `struct logo_data_extra` track selected logo images, rotation buffers, and extra-logo counts. Rendering uses `struct fb_image`.

## Control Flow
Preparation selects the appropriate logo for the framebuffer depth/visual, installs or converts palettes, handles rotation buffers, and adjusts available screen rows. Showing computes placement, repeats logos according to `fb_logo_count`, calls `fb_do_show_logo()`/`fb_show_logo_line()`, and then renders optional extra logos when configured.

## Dependencies
It depends on `CONFIG_LOGO`, fbdev imageblit support through driver `fbops`, linux logo data, framebuffer visual/depth metadata, color map helpers, memory allocation, and optional `CONFIG_FB_LOGO_EXTRA`.

## Integration Points
fbdev core registration/display setup calls `fb_prepare_logo()` and `fb_show_logo()` through declarations in `fb_internal.h`. The actual drawing enters driver or generic `fb_imageblit` operations.

## Risks
Palette conversion must not corrupt user-visible color maps more than intended. Rotation requires temporary buffers sized to the logo dimensions. Logo placement must account for limited screen height, centering, and multiple CPUs/logos without writing outside the visible area.

## Test and Build Signals
Build coverage requires `CONFIG_LOGO`, with optional extra-logo paths under `CONFIG_FB_LOGO_EXTRA`. Runtime signals include a visible correctly colored logo at boot, correct behavior for pseudocolor/truecolor/directcolor visuals, correct rotation, no logo when the screen is too small, and extra logos rendering in order.
