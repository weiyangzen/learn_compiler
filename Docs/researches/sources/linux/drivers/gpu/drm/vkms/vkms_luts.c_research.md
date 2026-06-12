# Research: sources/linux/drivers/gpu/drm/vkms/vkms_luts.c

## Purpose
This file supplies VKMS built-in color transfer lookup tables. It defines linear EOTF, sRGB EOTF, and inverse sRGB EOTF tables as static `drm_color_lut` arrays and exports `vkms_color_lut` descriptors that other VKMS color pipeline code can use without generating tables at runtime.

## Important APIs/data structures
- `linear_array[LUT_SIZE]`, `srgb_array[LUT_SIZE]`, and `srgb_inv_array[LUT_SIZE]` are 256-entry `struct drm_color_lut` tables with identical red, green, and blue values.
- `linear_eotf`, `srgb_eotf`, and `srgb_inv_eotf` wrap the arrays with `.base`, `.lut_length`, and `.channel_value2index_ratio`.
- `EXPORT_SYMBOL()` exposes the three LUT descriptors to other linked VKMS objects.

## Control flow
There is no runtime control flow beyond static initialization. Consumers select one of the exported descriptors and index into the precomputed array according to the ratio stored in `channel_value2index_ratio`.

## Dependencies
The file includes DRM mode color definitions from `<drm/drm_mode.h>` and VKMS-local declarations from `vkms_drv.h` and `vkms_luts.h`. The table size is coupled to `LUT_SIZE` from the header and to the `struct vkms_color_lut` shape declared in VKMS internals.

## Integration points
The descriptors integrate with VKMS color operations that need canonical transfer curves for linear and sRGB conversions. The symbols are link-visible inside the kernel build, allowing colorop or composer code to reference them directly.

## Risks
The arrays are hand-embedded generated data, so accidental edits can silently change color behavior. `channel_value2index_ratio` must stay consistent with 16-bit channel input and 256 table entries. The file duplicates one table entry pattern many times, making visual review hard.

## Test/build signals
Build signals are successful compilation against `struct drm_color_lut` and `struct vkms_color_lut`. Behavioral signals come from VKMS color pipeline tests or KMS CRC comparisons that exercise linear, sRGB, and inverse sRGB paths.
