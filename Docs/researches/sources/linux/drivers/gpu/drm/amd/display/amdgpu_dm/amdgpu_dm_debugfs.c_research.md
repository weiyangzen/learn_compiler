# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_debugfs.c

## Purpose

`amdgpu_dm_debugfs.c` exposes AMDGPU Display Manager debug and test controls through DRM debugfs. It creates connector-, CRTC-, and device-level entries for DP link training, PHY settings, DSC status and overrides, hotplug simulation, MST topology, PSR/Replay, backlight state, DMUB trace/state buffers, IPS telemetry, timing sync, visual-confirm flags, secure-display CRC windows, and other display diagnostics.

The file is not core display policy; it is an operator/test interface over live DM/DC state. Many write handlers directly mutate connector fields, CRTC state flags, or DC debug/config fields so later modesets, link training, or firmware calls observe the requested override.

## Important APIs/Data Structures

- Public init APIs:
  - `connector_debugfs_init(struct amdgpu_dm_connector *connector)`
  - `crtc_debugfs_init(struct drm_crtc *crtc)`
  - `dtn_debugfs_init(struct amdgpu_device *adev)`
- `parse_write_buffer_into_params()` is the shared hex-parameter parser for most write handlers.
- `dp_debugfs_entries[]`, `hdmi_debugfs_entries[]`, and `connector_debugfs_entries[]` define per-connector files and their `file_operations`.
- Device-level debugfs attributes include `trigger_hpd_mst_ops`, `force_timing_sync_ops`, `disable_hpd_ops`, `visual_confirm_fops`, `skip_detection_link_training_fops`, `dmub_trace_mask_fops`, and IPS residency/status fops.
- CRTC debugfs uses `amdgpu_current_bpc_fops`, `amdgpu_current_colorspace_fops`, and, under `CONFIG_DRM_AMD_SECURE_DISPLAY`, CRC window attribute fops.
- DMUB trace structures `dmub_debugfs_trace_header` and `dmub_debugfs_trace_entry` describe the ring buffer exposed by `dmub_tracebuffer_show()`.

## Control Flow

Initialization is split by scope:

1. `connector_debugfs_init()` checks connector type and creates DP/eDP entries, eDP-only PSR/Replay/backlight/ILR entries, common connector entries, and HDMI entries.
2. `crtc_debugfs_init()` creates CRTC color-depth/colorspace files and optionally secure-display CRC controls beneath the CRTC `crc` debugfs directory.
3. `dtn_debugfs_init()` creates root DRM-minor files for MST topology, DM capabilities, DTN log, DP debug workarounds, DMUB trace controls, HPD controls, DCC bits, and IPS files when supported.

Most read handlers gather state from `amdgpu_dm_connector`, `dc_link`, `pipe_ctx`, `display_stream_compressor`, `dm_crtc_state`, `dc`, or DMUB shared buffers, then format data into a user buffer or `seq_file`.

Most write handlers parse one or more hex values from userspace, validate ranges, and then either:

- set a preferred link-training override through `dc_link_set_preferred_training_settings()`;
- program a test pattern or PHY settings through DC link APIs;
- set DSC override fields in `aconnector->dsc_settings` and mark `dm_crtc_state->dsc_force_changed`;
- trigger HPD/hotplug paths through DC detection plus DRM hotplug events;
- update DC debug flags or DM runtime fields directly;
- call DMUB GPINT/trace/IPS helpers.

Locking is local to the state being touched: mode config and CRTC locks protect connector/CRTC state, `adev->dm.dc_lock` protects DC operations, `aconnector->hpd_lock` protects hotplug/MST connector manipulation, and `event_lock` protects CRC IRQ parameters.

## Dependencies

This file depends on Linux debugfs, seq_file, copy-to/from-user helpers, DRM connector/CRTC/debugfs infrastructure, DRM MST helpers, CEC notifier support, and AMD display headers. Key internal dependencies include `dc_link_*`, `dc_stream_send_dp_sdp()`, `dc_dmub_*`, `dm_helpers_dp_read_dpcd()`, `amdgpu_dm_update_connector_after_detect()`, `dm_restore_drm_connector_state()`, `amdgpu_dm_trigger_timing_sync()`, `amdgpu_dm_psr_disable()` when secure display is enabled, and DMUB service memory windows.

Compile-time feature gates:

- `CONFIG_DRM_AMD_SECURE_DISPLAY` enables secure-display CRC window and polynomial controls.
- IPS debugfs files are created only when `adev->dm.dc->caps.ips_support` is true.

## Integration Points

- Connector bring-up calls `connector_debugfs_init()` with the connector's `base.debugfs_entry`.
- CRTC debugfs setup calls `crtc_debugfs_init()` after DRM CRTC debugfs exists.
- Device/root debugfs setup calls `dtn_debugfs_init()` using `adev_to_drm(adev)->primary->debugfs_root`.
- DSC debugfs overrides feed later atomic check/commit behavior through `aconnector->dsc_settings` and `dm_crtc_state->dsc_force_changed`.
- Link-setting and ILR controls feed DC link training through `dc_link_set_preferred_training_settings()`.
- Hotplug controls feed regular DRM userspace notification paths through `drm_kms_helper_connector_hotplug_event()` and `drm_kms_helper_hotplug_event()`.
- DMUB trace mask/event controls communicate with firmware through GPINT and `dc_dmub_trace_event_control()`.

## Risks

- Several read paths scan `MAX_PIPES` and then dereference `pipe_ctx` fields; incorrect assumptions about finding a matching pipe could become null or out-of-bounds bugs.
- Debugfs write handlers intentionally mutate live display state, so lock ordering around `mode_config.mutex`, `connection_mutex`, CRTC mutexes, `dc_lock`, and HPD locks is critical.
- Many buffers use fixed sizes and manual user-copy loops; parser or formatting changes can introduce truncation or invalid reads.
- Test pattern and HPD controls can disable HPD or force link settings, which may leave hardware in a nonstandard diagnostic state until reset.
- `debugfs_create_file_unsafe()` is used for several entries; object lifetime must remain valid for the debugfs file lifetime.
- Secure-display CRC controls share `dm_irq_params` with interrupt/CRC handling and must keep event-lock protection correct.

## Test/Build Signals

- Build coverage requires `CONFIG_DEBUG_FS`; secure-display paths additionally require `CONFIG_DRM_AMD_SECURE_DISPLAY`.
- Useful runtime smoke tests are reading connector entries such as `link_settings`, `dp_dsc_fec_support`, `is_mst_connector`, eDP PSR/Replay state, root `amdgpu_dm_capabilities`, and DMUB trace files.
- Write-path validation should exercise invalid and valid inputs for `link_settings`, `mst_link_settings`, `phy_settings`, `test_pattern`, DSC overrides, `max_bpc`, ILR, and HPD triggers.
- IGT/debugfs-oriented tests can validate the capability output, MST topology dump, current BPC/colorspace, and IPS residency reporting on supported hardware.
