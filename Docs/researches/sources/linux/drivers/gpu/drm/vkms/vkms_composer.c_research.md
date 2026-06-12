# Research: sources/linux/drivers/gpu/drm/vkms/vkms_composer.c

## Purpose
Implements VKMS software composition, CRC generation, writeback row emission, CRTC gamma LUT application, and plane color pipeline transforms. It turns active plane states into a composed ARGB16 line buffer per output frame.

## Important APIs/Data Structures
Uses `struct vkms_crtc_state`, `vkms_plane_state`, `vkms_writeback_job`, `line_buffer`, `pixel_argb_u16`, `pixel_argb_s32`, `vkms_color_lut`, and DRM colorop/CTM/LUT types. Important exported or externally used APIs include `vkms_composer_worker`, `vkms_get_crc_sources`, `vkms_verify_crc_source`, `vkms_set_crc_source`, and `vkms_set_composer`. KUnit-visible helpers include `lerp_u16`, `get_lut_index`, `apply_lut_to_channel_value`, and `apply_3x4_matrix`.

## Control Flow
The vblank path queues `vkms_composer_worker`. The worker snapshots pending frame/writeback/LUT state under `composer_lock`, composes if CRC work is pending, signals writeback completion if needed, and appends CRC entries for each missed frame. Composition allocates one stage and one output line buffer, fills each output row with background color, blends active planes in z-order, applies gamma LUT, updates CRC32, and writes back when a writeback job exists. Plane blending maps destination row coordinates into source coordinates, accounts for rotation direction, clamps bounds, reads pixels via the plane's `pixel_read_line`, runs pre-blend color pipeline ops, then premultiplied-alpha blends into the output line.

## Dependencies
Depends on DRM atomic, blend, colorop, fixed-point, framebuffer, vblank, and CRC32 helpers; VKMS LUT tables; format callbacks; writeback row conversion; and locks/workqueues managed by CRTC state.

## Integration Points
Called from CRTC vblank scheduling and atomic commit flushing. Consumes plane state prepared by CRTC/plane atomic checks and format functions from `vkms_formats.c`. Exposes CRC source hooks through CRTC funcs and coordinates writeback via `vkms_writeback_row`.

## Risks
Concurrency is subtle: `output->lock` publishes composer state while `composer_lock` protects pending frame/writeback fields. A slow worker can fall behind vblank and must emit repeated CRC entries. The stage buffer is reused per plane/row, so transform/blend bounds must stay correct. Unsupported missing format callbacks or null iosys maps return errors after WARNs. Color pipeline handling returns early if a colorop state is missing, which skips remaining pixels in that call.

## Test/Build Signals
No local run was executed. KUnit color tests cover LUT and matrix helpers, but full composition, rotation, writeback, and race behavior require DRM/KMS or IGT-style runtime tests.
