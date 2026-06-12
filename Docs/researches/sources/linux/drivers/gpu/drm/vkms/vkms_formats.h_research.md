# Research: sources/linux/drivers/gpu/drm/vkms/vkms_formats.h

## Purpose
Declares VKMS pixel format conversion APIs used by plane setup, composition, writeback, and KUnit tests.

## Important APIs/Data Structures
Declares `get_pixel_read_line_function`, `get_pixel_write_function`, and `get_conversion_matrix_to_argb_u16`. Under `CONFIG_KUNIT`, exposes `argb_u16_from_yuv161616` for direct unit testing. These APIs use `pixel_read_line_t`, `pixel_write_t`, and `struct conversion_matrix` from `vkms_drv.h`.

## Control Flow
The header has no runtime control flow. It defines the lookup contract: callers pass a DRM FourCC or color encoding/range and receive function pointers or conversion matrices prepared by `vkms_formats.c`.

## Dependencies
Depends on `vkms_drv.h` for VKMS pixel and callback types and on DRM color enum types through included headers.

## Integration Points
Included by `vkms_formats.c`, format KUnit tests, and VKMS paths that select plane read/write conversion callbacks.

## Risks
The lookup functions in the implementation intentionally BUG on unsupported formats, so callers must only pass formats already validated by atomic checks. KUnit-only exposure of `argb_u16_from_yuv161616` should not become a production API accidentally.

## Test/Build Signals
No build was run. Compile-time signal is successful use by VKMS objects and `vkms_format_test.c` when KUnit tests are enabled.
