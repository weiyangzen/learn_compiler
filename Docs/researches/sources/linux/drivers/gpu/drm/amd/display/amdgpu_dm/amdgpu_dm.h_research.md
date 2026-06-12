# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.h

## Purpose

`amdgpu_dm.h` is the central display-manager contract for the AMDGPU Display Manager layer. It declares the shared state objects, constants, helper macros, and cross-file APIs that connect DRM/KMS objects to AMD Display Core (DC), DMUB, DMCU, PSR/Replay, FreeSync, MST, backlight, color management, CRC, and connector handling.

The header states that this component provides display-related functionality and is the only component intended to call DAL/DC APIs for the amdgpu driver-facing path. KMS-facing callbacks are declared elsewhere, but this file exposes the internal object model used by the implementation files in this subset.

## Important APIs and Data Structures

`struct amdgpu_display_manager` is the main device-level object. It owns the DC handle, DMUB service and firmware buffers, DRM device pointer, global atomic private object, DC and audio locks, IRQ handler tables, backlight devices and caps, FreeSync and HDCP workqueues, cached atomic/DC state, framebuffer compression and boot-time CRC buffers, MST encoders, delayed HPD work, secure-display context when enabled, and multiple quirk/configuration flags.

`struct amdgpu_dm_connector` wraps `struct drm_connector` and binds it to `dc_link`, `dc_sink`, MST topology data, AUX/I2C support, audio instance state, FreeSync/Adaptive Sync info, DSC preferences, HPD debounce state, eDP PSR/Replay restrictions, and automated-testing timing fields.

`struct dm_plane_state` wraps `struct drm_plane_state` and adds DC plane state plus AMD private plane color-management blobs and transfer functions: degamma LUT/TF, HDR multiplier, 3x4 CTM, shaper LUT/TF, 3D LUT, blend LUT/TF.

`struct dm_crtc_state` wraps `struct drm_crtc_state` and stores the active DC stream, color-management flags, active plane count, CRC skip count, FreeSync config/info packet, ABM level, regamma transfer function, cursor mode, and mode/update metadata.

`struct dm_connector_state` wraps `struct drm_connector_state` and adds scaling, underscan, FreeSync capability, HDCP update flag, ABM controls, MST VCPI slots, and PBN.

Other important structures include `common_irq_params`, `vblank_control_work`, `idle_workqueue`, `vupdate_offload_work`, `amdgpu_dm_backlight_caps`, `dal_allocation`, `hpd_rx_irq_offload_work_queue`, and `hpd_rx_irq_offload_work`.

Color constants include `MAX_COLOR_3DLUT_SIZE`, `MAX_COLOR_3DLUT_BITDEPTH`, `MAX_COLOR_LUT_ENTRIES`, and `MAX_COLOR_LEGACY_LUT_ENTRIES`. `enum amdgpu_transfer_function` defines the AMD private transfer-function values consumed by `amdgpu_dm_color.c`.

The public prototypes include connector state helpers, stream creation, atomic private-state retrieval, color-management creation and update functions, HDMI/CEC helpers, DMUB AUX/config calls, GPU memory allocation helpers, headless detection, and idle workqueue creation.

## Control Flow

This header does not implement runtime control flow, but it defines the data paths that implementation files use:

1. DRM objects are wrapped by DM-specific state containers through `container_of` macros such as `to_amdgpu_dm_connector`, `to_dm_crtc_state`, `to_dm_atomic_state`, and `to_dm_connector_state`.
2. Atomic commits move through DRM state objects into DM state wrappers, then into DC objects such as `dc_stream_state` and `dc_plane_state`.
3. Interrupt handling uses the IRQ parameter arrays inside `amdgpu_display_manager` and the work structures declared here to defer work that may sleep.
4. Color management starts with DRM/AMD properties stored in `dm_plane_state` and `dm_crtc_state`, then implementation code translates them into DC transfer functions, matrices, and LUT objects.
5. Secure display, when built, hangs off `amdgpu_display_manager.secure_display_ctx`, which is declared via `amdgpu_dm_crc.h`.

## Dependencies

The header depends directly on DRM atomic, connector, CRTC, plane, writeback, and DP MST helper types. It also includes AMD/DC headers such as `link_service_types.h`, `irq_types.h`, `signal_types.h`, `amdgpu_dm_crc.h`, and `mod_info_packet.h`.

Many fields rely on types declared elsewhere in the AMD display stack: `struct dc`, `struct dc_stream_state`, `struct dc_plane_state`, `struct dc_link`, `struct dc_sink`, `struct dmub_srv`, `struct amdgpu_bo`, `struct mod_freesync`, `struct hdcp_workqueue`, `struct amdgpu_i2c_adapter`, `struct amdgpu_encoder`, and firmware/DMUB command structures.

Conditional dependencies include `CONFIG_DRM_AMD_SECURE_DISPLAY` for secure-display context storage and `AMD_PRIVATE_COLOR` for private color-management property support in implementation files.

## Integration Points

`amdgpu_dm_color.c` consumes the transfer-function enum, color constants, and `dm_plane_state`/`dm_crtc_state` layout. `amdgpu_dm_colorop.c` uses the color constants and display-manager DC capability access through the device object.

`amdgpu_dm_crc.c` integrates with `amdgpu_display_manager`, `amdgpu_dm_connector`, and `dm_crtc_state` to configure CRC capture and secure-display ROI handling.

`amdgpu_dm_crtc.c` creates and maintains `amdgpu_crtc` objects, uses `dm_crtc_state`, schedules `vblank_control_work`, creates `idle_workqueue`, and registers callbacks declared in the CRTC header.

Connector, MST, AUX, backlight, FreeSync, HDCP, HDMI, and DMUB helpers in other files are tied together through the structures and prototypes declared here.

## Risks

This header is a broad ownership boundary. Changes to field layout or semantics can affect many display paths: atomic commits, IRQ handlers, color management, DP MST, PSR/Replay, secure display, and suspend/resume state.

The display manager contains several concurrency primitives. Misuse of `dc_lock`, `audio_lock`, `irq_handler_list_table_lock`, workqueues, or completions can create races between atomic commits, interrupt handlers, and deferred work.

Conditional feature fields make build configuration important. Code assuming `secure_display_ctx` or private color properties exist must be guarded by the matching build flags.

The color-management constants are treated as hardware/API contracts by the color implementation. Changing LUT sizes or transfer-function enum order would break userspace property interpretation or DC programming assumptions.

## Test and Build Signals

Primary build signals are successful compilation across configurations with and without `CONFIG_DRM_AMD_SECURE_DISPLAY`, `CONFIG_DEBUG_FS`, and `AMD_PRIVATE_COLOR`.

Runtime signals include successful DRM device registration, connector detection, MST setup, vblank/pageflip IRQ behavior, color property exposure, and suspend/resume restoration through cached DRM/DC state.

Color-management tests should confirm advertised LUT sizes, transfer-function properties, and `COLOR_PIPELINE` compatibility. CRC/debugfs and secure-display tests should confirm the `amdgpu_dm_crc.h` declarations match available callbacks in the selected build.
