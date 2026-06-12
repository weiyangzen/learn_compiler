# Research: sources/linux/include/drm/drm_color_mgmt.h

## Purpose
This header declares DRM color management helpers for CRTC gamma/degamma/CTM properties, plane color encoding/range properties, LUT validation, and legacy palette/gamma loading. It provides common conversions from userspace color property blobs to hardware-friendly values.

## Important APIs/data structures
- `drm_color_lut_extract()` and `drm_color_lut32_extract()` clamp and round user LUT entries to hardware precision.
- `drm_color_ctm_s31_32_to_qm_n()` converts signed-magnitude CTM values to hardware Qm.n representation.
- `drm_crtc_enable_color_mgmt()` and `drm_mode_crtc_set_gamma_size()` create/size CRTC color properties.
- `drm_color_lut_size()` and `drm_color_lut32_size()` compute blob entry counts.
- `enum drm_color_encoding` and `enum drm_color_range` define plane YCbCr encoding/range values.
- `drm_plane_create_color_properties()` attaches plane color properties.
- `enum drm_color_lut_tests`, `drm_color_lut_check()`, and `drm_color_lut32_check()` validate LUT constraints.
- Gamma/palette load/fill helpers target 888, 565, 555, 332, and 8-bit formats.

## Control flow
Drivers enable color management during CRTC or plane initialization. Userspace submits LUT or CTM blobs through atomic properties. Atomic check or helper code validates blob shape and monotonic/equal-channel requirements, then commit code extracts or converts values for hardware programming.

## Dependencies
The header includes Linux ctype/math helpers and `drm_property.h`, and references CRTC, plane, property blob, `drm_color_lut`, and `drm_color_lut32` types from DRM mode/property UAPI definitions.

## Integration points
CRTC gamma/degamma/CTM pipelines, plane YCbCr conversion controls, legacy gamma IOCTL support, and framebuffer palette paths use these helpers. It also intersects with newer per-plane color operation support in `drm_colorop.h`.

## Risks
Precision conversion must avoid overflow and round consistently with userspace expectations. LUT validation flags must match hardware constraints; accepting decreasing or unequal-channel LUTs on constrained hardware can produce wrong colors. Blob sizes must be multiples of the expected LUT element type.

## Test/build signals
Build coverage comes from color-capable DRM drivers. Runtime signals include IGT color tests, gamma LUT and CTM property tests, plane color encoding/range tests, palette/gamma legacy paths, and visual or CRC-based color validation.
