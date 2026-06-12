# Research: sources/linux/drivers/video/fbdev/core/fbmon.c

## Purpose
`fbmon.c` parses monitor EDID data, builds monitor specifications and mode databases, computes VESA GTF timings, validates modes against monitor limits, converts generic videomodes to fbdev modes, and exposes firmware EDID for the primary graphics adapter.

## Important APIs and Data Structures
Key public APIs are `fb_parse_edid()`, `fb_edid_to_monspecs()`, `fb_destroy_modedb()`, `fb_get_mode()`, `fb_validate_mode()`, `fb_videomode_from_videomode()`, `of_get_fb_videomode()`, and `fb_firmware_edid()`. Important data structures include `struct fb_monspecs`, `struct fb_videomode`, `struct __fb_timings`, and the local broken-EDID quirk table. EDID helpers classify descriptor blocks, verify headers/checksums, parse vendor/display/chroma/DPMS data, and extract established, standard, detailed, and descriptor-provided timings.

## Control Flow
EDID parsing first applies known broken-EDID fixes, validates checksum and header, then extracts vendor and display characteristics. `fb_create_modedb()` collects detailed timings first, then established VESA modes, standard timing descriptors, and additional standard timing descriptors embedded in monitor blocks. Monitor limits are read from range descriptors or estimated from supported modes. `fb_get_mode()` computes GTF timings from vertical refresh, horizontal scan, pixel clock, or maximum monitor capability and fills `fb_var_screeninfo`. `fb_validate_mode()` recomputes h/v frequency and pixel clock from a proposed mode and compares them with monitor limits.

## Dependencies
The file depends on EDID field macros from `../edid.h`, VESA/DMT mode tables, framebuffer timing macros, PCI and sysfb firmware EDID data, optional `CONFIG_FB_MODE_HELPERS`, optional `CONFIG_VIDEOMODE_HELPERS`, optional devicetree video mode support, and integer square-root math.

## Integration Points
Framebuffer drivers use EDID parsing to populate `info->monspecs` and `info->modelist`. `modedb.c` and `fbcvt.c` provide complementary mode lookup/generation. Devicetree display timing consumers can use `of_get_fb_videomode()` when videomode helpers are enabled. Firmware EDID data is sourced from sysfb only for the primary graphics adapter.

## Risks
EDID is untrusted binary data; descriptor classification, mode counts, and timing math must stay bounded. The broken-EDID repair path mutates the EDID buffer and checksum. Estimated monitor limits may be overly permissive or restrictive when EDID lacks a range descriptor. GTF integer calculations can overflow or divide by invalid totals if inputs are malformed. With `CONFIG_FB_MODE_HELPERS` disabled, major APIs become stubs returning failure/no-op behavior.

## Test and Build Signals
Build coverage should include mode helpers on/off, videomode helpers, devicetree support, and firmware EDID support. Runtime signals include successful EDID checksum/header handling, correct preferred-mode selection, generated modelist length, validation of modes inside/outside monitor ranges, and correct fallback to safe 640x480@60-like limits when monitor specs are invalid.
