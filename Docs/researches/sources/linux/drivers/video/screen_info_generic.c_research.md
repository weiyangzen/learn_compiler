# Research: sources/linux/drivers/video/screen_info_generic.c

## Purpose
This file converts firmware `struct screen_info` data into generic resource and pixel-format descriptions. It supports legacy text/graphics apertures and linear framebuffer resources for VESA/EFI-style firmware displays.

## Important APIs/Data Structures
Exported APIs are `screen_info_resources()`, `__screen_info_lfb_bits_per_pixel()`, and `screen_info_pixel_format()`. Internal helpers initialize `struct resource` entries and classify EGA/VGA graphics modes. Pixel output is described with `struct pixel_format`.

## Control Flow
`screen_info_resources()` switches on `screen_info_video_type(si)` and fills caller-provided resource slots for MDA, CGA, EGA, VGA, VLFB, or EFI, returning the number filled or `-EINVAL` for unsupported types. Linear framebuffer cases require nonzero base and size. `__screen_info_lfb_bits_per_pixel()` resolves ambiguous depth/bpp information by taking the maximum of reported depth and color/reserved channel extents. `screen_info_pixel_format()` supports VLFB/EFI only and fills either indexed format for depth <= 8 or channel offsets/lengths for direct-color modes.

## Dependencies
The file depends on screen_info helpers/macros, ioport resources, pixel-format structures, and exported symbol support.

## Integration Points
System framebuffer and PCI fixup code can use these helpers to reserve firmware display resources, identify a parent device, or describe firmware framebuffer pixel layout to display drivers.

## Risks
Unsupported video types return `-EINVAL` even if a platform might have usable data. Resource filling is bounded by caller `num`, so callers must interpret the returned count carefully. Pixel-format support is deliberately limited to linear framebuffer types.

## Test/Build Signals
Build signals are exported symbols. Tests should cover each supported video type, small resource arrays, zero base/size linear framebuffers, ambiguous 15/16/32-bpp layouts, indexed formats, and unsupported type returns.
