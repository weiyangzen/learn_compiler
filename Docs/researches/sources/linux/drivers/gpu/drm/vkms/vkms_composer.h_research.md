# Research: sources/linux/drivers/gpu/drm/vkms/vkms_composer.h

## Purpose
Declares composer helper types and KUnit-visible color helper prototypes used by VKMS color tests.

## Important APIs/Data Structures
Defines `enum lut_channel` with `LUT_RED`, `LUT_GREEN`, `LUT_BLUE`, and `LUT_RESERVED`. Under `CONFIG_KUNIT`, declares `lerp_u16`, `get_lut_index`, `apply_lut_to_channel_value`, and `apply_3x4_matrix`.

## Control Flow
There is no runtime control flow in this header. It gates helper visibility by `IS_ENABLED(CONFIG_KUNIT)` and relies on `kunit/visibility.h` annotations in the implementation.

## Dependencies
Depends on `vkms_drv.h` for `struct vkms_color_lut` and pixel types, plus KUnit visibility support.

## Integration Points
Included by `vkms_composer.c` and `tests/vkms_color_test.c`. The channel enum must match the memory order of fields inside `struct drm_color_lut`, because implementation code indexes LUT entries as `__u16` arrays.

## Risks
Changing enum order breaks LUT channel selection. Prototypes are intentionally test-only; production users should call higher-level composer paths instead of these helpers directly.

## Test/Build Signals
No build was run. Successful KUnit builds verify that the conditional prototypes match exported symbols from `vkms_composer.c`.
