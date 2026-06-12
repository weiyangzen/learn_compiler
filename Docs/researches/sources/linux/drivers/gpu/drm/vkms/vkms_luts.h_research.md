# Research: sources/linux/drivers/gpu/drm/vkms/vkms_luts.h

## Purpose
This header declares the shared VKMS color LUT constants used by VKMS color-management code.

## Important APIs/data structures
- `LUT_SIZE` fixes each built-in table at 256 entries.
- `linear_eotf`, `srgb_eotf`, and `srgb_inv_eotf` are extern `const struct vkms_color_lut` descriptors implemented in `vkms_luts.c`.
- The include guard is `_VKMS_LUTS_H_`.

## Control flow
There is no runtime control flow. The header provides compile-time access to the LUT size and exported descriptors.

## Dependencies
The declarations depend on `struct vkms_color_lut` being visible to translation units that include this header. In practice that type is supplied by VKMS private headers such as `vkms_drv.h`.

## Integration points
VKMS colorop and composer code can include this header to select the linear or sRGB transfer tables without knowing where the backing arrays live.

## Risks
The header does not include the file that declares `struct vkms_color_lut`, so include order matters. Changing `LUT_SIZE` requires regenerating all arrays in `vkms_luts.c` and updating any indexing math.

## Test/build signals
Header build coverage comes from files that include it together with VKMS private type declarations. Link coverage requires `vkms_luts.c` to provide all three extern symbols.
