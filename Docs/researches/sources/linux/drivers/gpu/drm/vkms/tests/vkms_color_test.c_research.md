# Research: sources/linux/drivers/gpu/drm/vkms/tests/vkms_color_test.c

## Purpose
Provides KUnit coverage for VKMS color pipeline helpers: LUT indexing, fixed-point interpolation, linear and sRGB LUT behavior, inverse sRGB round-tripping, and 3x4 color transform matrices.

## Important APIs/Data Structures
Uses `struct drm_color_lut`, `struct vkms_color_lut`, `struct pixel_argb_s32`, `struct drm_color_ctm_3x4`, and exported KUnit helpers `lerp_u16`, `get_lut_index`, `apply_lut_to_channel_value`, and `apply_3x4_matrix`. Test vectors include a 16-entry linear LUT, interpolation cases around half/edge values, a 50 percent desaturation matrix, and a BT.709 encoding matrix.

## Control Flow
Each KUnit case initializes reference data, calls a color helper, and checks exact or bounded results. LUT tests verify floor/ceil index behavior and 8-bit-scale LUT endpoints. sRGB inverse/sRGB tests accept a one-step tolerance after round trip. Matrix tests mutate pixels through `apply_3x4_matrix` and verify preservation of neutral colors or expected channel ranges.

## Dependencies
Depends on KUnit, DRM fixed-point utilities, DRM mode color structs, `vkms_composer.h`, `vkms_drv.h`, and `vkms_luts.h`. It imports `EXPORTED_FOR_KUNIT_TESTING`.

## Integration Points
Validates helper functions used by `vkms_composer.c` during gamma LUT and plane color pipeline processing. It is included in the test aggregate by `tests/Makefile`.

## Risks
The tests focus on scalar helper behavior, not full-plane composition or concurrent CRTC state handling. Some BT.709 expectations are range checks rather than exact values, which is practical for fixed-point arithmetic but can miss small regressions inside accepted windows.

## Test/Build Signals
No KUnit run was executed. Expected suite name is `vkms-color`; it should build only when `CONFIG_DRM_VKMS_KUNIT_TEST` enables this test object.
