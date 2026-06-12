# Research: sources/linux/drivers/gpu/drm/tests/drm_format_helper_test.c

## Purpose

This file is a KUnit suite for DRM framebuffer format helper routines. It verifies conversions from XRGB8888 into many destination formats, byte swapping, clip offset calculation, and framebuffer memcpy behavior with different pitches, clip rectangles, and destination layouts.

## Important APIs and Data Structures

- `TEST_BUF_SIZE`, `TEST_USE_DEFAULT_PITCH`, `fmtcnv_state_mem`, and `fmtcnv_state` provide shared buffer and conversion-state setup.
- Result structs such as `convert_to_gray8_result`, `convert_to_rgb565_result`, `convert_to_argb8888_result`, `convert_to_mono_result`, `fb_swab_result`, `convert_to_xbgr8888_result`, and `convert_to_abgr8888_result` store expected destination pitches and expected pixel values.
- `struct convert_xrgb8888_case` groups a source pitch, clip rectangle, XRGB8888 input pixels, and expected outputs for all conversion helpers.
- `conversion_buf_size()`, `le16buf_to_cpu()`, `le32buf_to_cpu()`, and `cpubuf_to_le32()` help allocate and compare endian-aware buffers.
- `struct clip_offset_case` parameterizes `drm_fb_clip_offset()` behavior.
- `struct fb_memcpy_case` parameterizes framebuffer copying behavior.
- The tested APIs include XRGB8888 conversion helpers to GRAY8, RGB332, RGB565, XRGB1555, ARGB1555, RGBA5551, RGB888, BGR888, ARGB8888, XRGB2101010, ARGB2101010, MONO, XBGR8888, ABGR8888, plus `drm_fb_swab()`, `drm_fb_clip_offset()`, and `drm_fb_memcpy()`.

## Control Flow

The conversion tests are table-driven through `convert_xrgb8888_cases`. For each case, the test converts the source buffer over the configured clip rectangle into one destination format, using default or explicit destination pitch, then compares the produced bytes or endian-converted words against the expected result. The byte-swap test validates swapped 32-bit output. Clip offset tests compute an offset from format, pitch, and clip origin. Memcpy tests copy clipped framebuffer regions and compare destination memory to expected bytes under pitch and offset combinations.

## Dependencies

The file includes KUnit, DRM device, driver, file, format helper, FourCC, framebuffer, GEM framebuffer helper, KUnit helper, mode, print, and rect headers, plus the internal CRTC header. It relies heavily on DRM FourCC format definitions and helper implementations from `drm_format_helper.h`.

## Integration Points

The tested helpers are used by simple display drivers, shadow-plane paths, and framebuffer emulation code that must convert CPU-accessible XRGB8888 framebuffer data into hardware-specific formats. The tests validate API behavior at the memory-layout boundary: pitch handling, clipping, endian conversion, packed pixel formats, alpha insertion, monochrome packing, and raw framebuffer copying.

## Risks

The expected buffers encode exact bit packing, channel ordering, alpha defaults, luminance conversion, and endianness. Small changes in conversion formulas or byte order will produce broad failures. The shared static conversion state means tests assume single KUnit execution context for that state. Coverage is strong for known table cases but still finite; it does not prove all dimensions, pitches, and clips are safe.

## Test and Build Signals

The suite is named `drm_format_helper_test` and is registered with `kunit_test_suite()`. It contains parameterized KUnit cases for each XRGB8888 conversion target, swab, clip offset, and framebuffer memcpy. Build signals include successful compile against DRM format helper, FourCC, framebuffer, and rect APIs. Runtime signals are exact byte/word equality for generated destination buffers and exact offset/copy expectations.
