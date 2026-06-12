# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_irq_params.h

## Purpose

`amdgpu_dm_irq_params.h` defines `struct dm_irq_params`, the per-CRTC Display Manager state used by interrupt, vblank, VRR/FreeSync, CRC, secure display, and idle-optimization paths.

## Important APIs/Data Structures

- `struct dm_irq_params` fields:
  - `last_flip_vblank`: tracks the vblank counter around page flips.
  - `vrr_params`: current variable-refresh-rate parameters.
  - `stream`: active `dc_stream_state` associated with the CRTC.
  - `active_planes`: active plane count for the CRTC.
  - `allow_sr_entry`: controls whether panel self-refresh entry is allowed.
  - `freesync_config`: FreeSync module configuration.
  - Under `CONFIG_DEBUG_FS`, `crc_src` and `crc_poly_mode` expose debug CRC state.
  - Under both `CONFIG_DEBUG_FS` and `CONFIG_DRM_AMD_SECURE_DISPLAY`, `window_param[]` and `crc_window_activated` track secure-display CRC windows.

## Control Flow

The header has no functions. It provides storage embedded in AMDGPU CRTC objects and read/written by commit, IRQ, debugfs, CRC, PSR, and secure-display code.

## Dependencies

The header includes `amdgpu_dm_crc.h` for CRC source/window definitions. It references `struct mod_vrr_params`, `struct mod_freesync_config`, `struct dc_stream_state`, and secure-display CRC types supplied by included or surrounding AMD display headers.

## Integration Points

- CRTC interrupt handling uses `last_flip_vblank` and stream/plane state.
- FreeSync and VRR code consume `vrr_params` and `freesync_config`.
- ISM code consults `allow_sr_entry` when enabling panel self-refresh behavior.
- Debugfs CRC controls in `amdgpu_dm_debugfs.c` read and update `crc_poly_mode`, `window_param`, and `crc_window_activated`.
- Secure-display CRC capture depends on the window parameters when enabled.

## Risks

- Fields are shared across commit-time, IRQ-time, and debugfs paths; appropriate locking is required by users.
- Conditional fields change structure layout based on config options, so all users must be compiled under matching feature guards.
- `window_param` is bounded by `MAX_CRC_WINDOW_NUM`; debugfs currently updates index 0.

## Test/Build Signals

- Build with `CONFIG_DEBUG_FS` validates CRC fields and debugfs users.
- Build with `CONFIG_DRM_AMD_SECURE_DISPLAY` validates secure-display window fields.
- Runtime signals include stable vblank/pageflip accounting, correct FreeSync behavior, and functional CRC/secure-display debugfs controls.
