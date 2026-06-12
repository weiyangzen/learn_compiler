# Research: sources/linux/drivers/gpu/drm/vkms/vkms_formats.c

## Purpose
Implements pixel format conversion for VKMS composition and writeback. It reads framebuffer rows in many DRM formats into internal ARGB16 pixels, converts YUV to RGB using fixed-point matrices, and writes composed ARGB16 pixels back to selected framebuffer formats.

## Important APIs/Data Structures
Key APIs are `get_pixel_read_line_function`, `get_pixel_write_function`, `get_conversion_matrix_to_argb_u16`, `vkms_writeback_row`, and KUnit-exported `argb_u16_from_yuv161616`. Important structures include `vkms_frame_info`, `vkms_plane_state`, `line_buffer`, `pixel_argb_u16`, `conversion_matrix`, and DRM framebuffer/format info.

## Control Flow
Address helpers compute block-aware offsets for packed formats. Read-line callbacks are generated for ARGB8888-style, 16-bit, RGB565/BGR565, R1/R2/R4/R8, semiplanar YUV, and planar YUV formats. The composer asks for a read callback by FourCC; unsupported values are treated as a kernel bug because atomic checks should reject them earlier. YUV conversion chooses a BT.601/709/2020 full or limited matrix, swaps U/V columns for YVU/NV21-style formats, and converts/clamps to ARGB16. Writeback chooses a pixel-write callback and packs rows through `vkms_writeback_row`.

## Dependencies
Depends on DRM format metadata, fixed-point math, rectangle helpers, kernel min/max utilities, KUnit visibility, and VKMS types from `vkms_formats.h`/`vkms_drv.h`.

## Integration Points
Plane state stores `pixel_read_line` and `conversion_matrix` for the composer. Writeback jobs store `pixel_write`, and `vkms_composer.c` calls `vkms_writeback_row` after blending. `vkms_format_test.c` validates the YUV matrix path.

## Risks
Pixel addressing must respect block width/height, pitch, offsets, subsampling, and read direction for rotation. Unsupported formats call `BUG()`, so format allow-lists elsewhere must stay synchronized with these switch statements. Semiplanar and planar subsampling offset logic is easy to regress. Some writeback formats are supported for output only, not necessarily as plane inputs.

## Test/Build Signals
No KUnit run was executed. `vkms_format_test.c` covers YUV matrix conversion; broader coverage should include read-line direction/subsampling, packed monochrome formats, and writeback packing.
