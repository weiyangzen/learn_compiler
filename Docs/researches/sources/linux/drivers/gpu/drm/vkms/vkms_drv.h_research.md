# Research: sources/linux/drivers/gpu/drm/vkms/vkms_drv.h

## Purpose
Defines the shared VKMS driver types, constants, container macros, and cross-file function prototypes used by the VKMS subsystem.

## Important APIs/Data Structures
Defines resolution limits/defaults, overlay count, LUT size, `struct vkms_frame_info`, `pixel_argb_s32`, `pixel_argb_u16`, `line_buffer`, `vkms_writeback_job`, `enum pixel_read_direction`, `pixel_read_line_t`, `conversion_matrix`, `vkms_plane_state`, `vkms_plane`, `vkms_color_lut`, `vkms_crtc_state`, `vkms_output`, and `vkms_device`. Declares create/destroy, CRTC/output/plane init, CRC, composer, writeback, and colorop functions.

## Control Flow
No full control flow is implemented here. The header defines lifecycle contracts: configs create/destroy devices, output init builds DRM objects, CRTC/vblank paths schedule composer work, composer writes CRC/writeback rows, and optional colorops attach plane pipelines.

## Dependencies
Depends on Linux hrtimer support and DRM core headers for framebuffer, GEM, GEM atomic helpers, encoders, and writeback.

## Integration Points
Included across VKMS implementation and tests. It is the type boundary between config, CRTC, connector, composer, format, writeback, plane, colorop, and driver lifecycle files.

## Risks
Many structs contain pointers to DRM atomic state, iosys maps, and work items whose lifetimes are controlled elsewhere. Container macros assume exact embedding. `pixel_argb_u16` is machine-endian and explicitly not layout-compatible with wire pixel formats, so conversion helpers must be used.

## Test/Build Signals
No build was run. Successful compilation of VKMS objects and KUnit tests is the main signal that declarations match definitions.
