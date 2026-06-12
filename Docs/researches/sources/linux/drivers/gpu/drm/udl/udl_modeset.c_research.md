# Research: sources/linux/drivers/gpu/drm/udl/udl_modeset.c

## Purpose
Implements UDL DRM/KMS modesetting, connector/CRTC/plane setup, DisplayLink register command generation, damage upload, and mode validation.

## Important APIs and Data Structures
Key functions include register command builders, `udl_set_display_mode()`, `udl_handle_damage()`, primary-plane atomic check/update callbacks, CRTC enable/disable callbacks, connector get-modes/detect callbacks, mode validation, and `udl_modeset_init()`. It uses shadow-plane helpers, shmem framebuffer access, `udl_proto.h` register constants, and UDL URB APIs.

## Control Flow
Atomic plane check prepares shadow buffering. Plane update computes damage, maps framebuffer data, and sends each damaged horizontal line through `udl_render_hline()`. CRTC enable programs color depth, base addresses, timing registers, blanking state, and a dummy render command into one URB. Disable sends powerdown blanking. Connector helpers read EDID and report connection state. Modeset init creates mode config, plane, CRTC, encoder, connector, and helper state.

## Dependencies
Depends on DRM atomic, damage, shmem, framebuffer, probe, vblank, EDID, and helper-vtable APIs plus local UDL transfer and protocol definitions.

## Integration Points
Called from `udl_init()` in `udl_main.c`; uses `udl_edid.c` for EDID and `udl_transfer.c` for compressed pixel upload.

## Risks
Command buffer size assumptions must match URB transfer buffers. Damage uploads depend on supported cpp/log-bpp values. Mode validation enforces SKU pixel limits, so descriptor parsing impacts modes.

## Test and Build Signals
Signals include connector detection, EDID mode listing, successful atomic modesets, correct damaged-region uploads, and no command overruns in enable/disable paths.
