# Research: sources/linux/include/drm/drm_format_helper.h

## Purpose
`drm_format_helper.h` declares CPU-side framebuffer copy and pixel-format conversion helpers, plus reusable temporary conversion state.

## Important APIs/Data Structures
`struct drm_format_conv_state` owns private temporary storage used across conversions. Initializers include `DRM_FORMAT_CONV_STATE_INIT` and `DRM_FORMAT_CONV_STATE_INIT_PREALLOCATED()`. APIs manage state init/copy/reserve/release, compute clipped offsets, copy memory, byte-swap, and convert XRGB8888/ARGB8888 into many target formats including RGB332, RGB565, RGB888/BGR888, ARGB/XBGR variants, 10-bit formats, gray, mono, gray2, and ARGB4444.

## Control Flow
Callers reserve or reuse conversion scratch state, map framebuffer memory into `iosys_map`s, choose a conversion function based on target hardware format, and pass framebuffer plus clip rectangle so only the affected region is copied or converted.

## Dependencies
It includes `linux/types.h` and forward-declares DRM device, format info, framebuffer, rect, and `iosys_map`.

## Integration Points
It is used by shadow-plane helpers, simple display drivers, fbdev damage flushing, and any driver whose hardware format differs from the userspace framebuffer format.

## Risks
Conversion code must respect pitches, offsets, clip rectangles, endian expectations, and temporary-buffer ownership. Preallocated conversion state is caller-owned and must not be freed by the helper. Large clips can require allocation and fail in constrained contexts.

## Test/Build Signals
Tests should compare pixel-exact conversions for each format, clipped copies, odd widths, pitch padding, endian-sensitive paths, scratch-buffer reuse, and allocation failure. Build validates prototypes against `iosys_map` and framebuffer types.
