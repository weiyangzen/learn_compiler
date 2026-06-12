# Research: sources/linux/drivers/media/common/v4l2-tpg/v4l2-tpg-core.c

## Purpose

This file implements the V4L2 test pattern generator. It configures pixel formats, allocates reusable line buffers, converts abstract pattern colors into encoded pixel values, generates pattern scanlines, overlays optional extras such as borders and squares, renders text, handles motion and field layout, and fills caller-provided video buffers.

## Important APIs and Data Structures

- Exported setup and lifetime APIs: `tpg_init()`, `tpg_alloc()`, `tpg_free()`, `tpg_s_fourcc()`, `tpg_s_crop_compose()`, and `tpg_reset_source()`.
- Exported rendering APIs: `tpg_fillbuffer()`, `tpg_fill_plane_buffer()`, `tpg_calc_text_basep()`, `tpg_gen_text()`, `tpg_g_interleaved_plane()`, `tpg_g_color_order()`, `tpg_update_mv_step()`, and `tpg_log_status()`.
- `struct tpg_data`: central mutable state defined in the TPG header. This file uses it for format, planes, buffers, dimensions, crop/compose rectangles, field mode, pattern selection, colorspace controls, cached line buffers, precalculated colors, and motion counters.
- `tpg_pattern_strings[]` and `tpg_aspect_strings[]`: exported string tables that must remain synchronized with the corresponding enums.
- `struct tpg_draw_params`: per-plane derived rendering parameters shared between pattern fill and extras fill.
- Cached buffers in `struct tpg_data`: `lines`, `downsampled_lines`, `contrast_line`, `black_line`, `random_line`, `textfg`, and `textbg`.

## Control Flow

Initialization starts with `tpg_init()`, which resets `struct tpg_data`, sets dimensions, default image controls, default field mode, default RGB24 pixel format, sRGB colorspace, and 100% fill. `tpg_alloc()` then allocates the line caches for the requested maximum width; `tpg_free()` releases them.

Format selection goes through `tpg_s_fourcc()`. It classifies the fourcc into RGB, luma, YCbCr, or HSV, sets plane and buffer counts, sets horizontal and vertical chroma downsampling, configures masks for grouped chroma samples, marks colors dirty, and computes `twopixelsize` per plane. Unsupported fourcc values return `false`.

Color preparation is demand-driven through `tpg_recalc()`. Dirty colors resolve default transfer, YCbCr, HSV, and quantization values from the selected colorspace, then `tpg_precalculate_colors()` calls `precalculate_color()` for each logical TPG color. That path handles CSC tables, noise and random colors, grayscale quality, RGB range overrides, brightness/contrast/saturation/hue, RGB/YCbCr/HSV/luma conversion, quantization, clamping, and bit-depth reduction for packed formats.

Line generation happens in `tpg_precalculate_line()`. It selects the logical color for each scaled source x coordinate via `tpg_get_color()`, converts two pixels at a time through `gen_twopix()`, and copies encoded bytes into per-pattern line caches. It also prepares vertically downsampled chroma lines, contrast/black/random fill lines, and text foreground/background pixels.

Buffer filling starts at `tpg_fillbuffer()`. For multi-buffer formats it fills one requested plane; for single-buffer multi-plane storage it walks all planes with offsets. `tpg_fill_plane_buffer()` recalculates caches, derives scaling and motion parameters, maps composed output lines to source frame lines and destination buffer lines, handles interleaved Bayer planes, skips rows for vertical downsampling, then calls `tpg_fill_plane_pattern()` followed by `tpg_fill_plane_extras()`.

Text rendering uses `tpg_calc_text_basep()` to derive field-aware base pointers and `tpg_gen_text()` to draw 8x16 font glyphs with one of four typed print helpers selected by two-pixel byte size.

## Dependencies

- Includes `<linux/module.h>` and `<media/tpg/v4l2-tpg.h>`.
- Uses V4L2 pixel format, colorspace, quantization, field, and standard macros from the media/V4L2 headers reached through the TPG header.
- Depends on color tables from `v4l2-tpg-colors.c`: `tpg_colors`, `tpg_csc_colors`, `tpg_rec709_to_linear`, and `tpg_linear_to_rec709`.
- Uses kernel allocation and utility APIs such as `vzalloc`, `vfree`, `array_size`, `array3_size`, `clamp`, `get_random_u8`, `get_random_u32_below`, `pr_info`, and module/export macros.
- Uses a global font pointer set by `tpg_set_font()`.

## Integration Points

- Media test, capture, output, and virtual drivers can use this file as a shared generator by embedding `struct tpg_data`, configuring it through exported setters, allocating line buffers, and calling `tpg_fillbuffer()` or `tpg_fill_plane_buffer()`.
- Pixel format integration is concentrated in `tpg_s_fourcc()` and `gen_twopix()`. Adding a format requires consistent classification, plane sizing, downsampling, and byte packing support.
- Colorspace integration is split between this file and `v4l2-tpg-colors.c`; CSC-safe bar rendering depends on the precomputed table matching the enum values used here.
- Text integration requires the caller to set `font8x16` with `tpg_set_font()` before calling `tpg_gen_text()`.
- Build integration is as a GPL kernel module component with exported GPL symbols.

## Risks

- The file contains many duplicated fourcc switch lists. A format added in one switch but missed in another can produce wrong plane counts, sizes, colors, or byte order.
- `tpg_pattern_strings[]` and `tpg_aspect_strings[]` rely on manual enum synchronization.
- Cached line buffers are sized by `max_line_width`; callers must allocate before filling and keep `scaled_width` within that limit.
- Chroma downsampling and field handling are subtle. Interlaced, sequential field, and vertically subsampled formats have different line pairing rules.
- Random/noise paths intentionally vary per generation, which makes byte-exact regression testing format-dependent.
- The global font pointer is process-global module state rather than per-generator state.
- Color conversion combines fixed-point math, clamping, V4L2 defaults, and format bit-depth reduction, so small changes can alter visible output across many formats.

## Test and Build Signals

- Compile signal is successful build of the V4L2 TPG module/object and its exported symbols.
- Format coverage should exercise representative RGB, packed YUYV, planar YUV420/YUV422, NV12/NV16/NV24, luma, HSV, and Bayer formats through `tpg_s_fourcc()` and `tpg_fillbuffer()`.
- Rendering checks should verify pattern order, crop/compose scaling, horizontal and vertical flips, field modes, motion, border/square overlays, percentage fill, and text overlay.
- Colorspace checks should include CSC color bars, limited/full quantization, BT.2020 constant-luminance conversion, and RGB range override cases.
- Memory checks should verify `tpg_alloc()` failure cleanup and that `tpg_free()` nulls cached pointers.
