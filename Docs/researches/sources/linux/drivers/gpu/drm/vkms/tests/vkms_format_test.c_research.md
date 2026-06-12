# Research: sources/linux/drivers/gpu/drm/vkms/tests/vkms_format_test.c

## Purpose
Provides KUnit coverage for YUV-to-ARGB conversion in the VKMS format layer. It verifies conversion matrices for BT.601, BT.709, and BT.2020 in full and limited range using generated reference colors.

## Important APIs/Data Structures
Defines `struct pixel_yuv_u16` and `struct yuv_u16_to_argb_u16_case` test vectors. Calls `get_conversion_matrix_to_argb_u16` and `argb_u16_from_yuv161616` from `vkms_formats.h`. Uses `struct conversion_matrix` and `struct pixel_argb_u16` from the VKMS driver types.

## Control Flow
The parameterized test iterates over color cases, builds the conversion matrix for `DRM_FORMAT_NV12` plus the case encoding/range, converts each YUV color to ARGB, and checks each channel against the expected ARGB value with a `0x1ff` tolerance. Case descriptions use DRM helpers to print encoding and range names.

## Dependencies
Depends on KUnit, DRM fixed-point/fourcc/color helpers, `drm_crtc_internal.h`, and `vkms_formats.h`. It imports `EXPORTED_FOR_KUNIT_TESTING` for format helper visibility.

## Integration Points
Validates the YUV conversion math used by semiplanar and planar read-line functions in `vkms_formats.c`, which feed the composer's internal ARGB16 line buffers.

## Risks
The suite validates conversion math but not memory addressing, subsampling stepping, rotation direction, planar vs semiplanar line reads, or writeback packing. It uses `DRM_FORMAT_NV12` for matrix selection, so YVU/NV21-style UV swapping is not directly covered here.

## Test/Build Signals
No KUnit run was executed. Expected suite name is `vkms-format`; it builds through `vkms-kunit-tests.o` when `CONFIG_DRM_VKMS_KUNIT_TEST` is enabled.
