# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crc.c

## Purpose

`amdgpu_dm_crc.c` implements DRM CRTC CRC source handling for AMDGPU DM and, when secure display is enabled, secure-display CRC window/ROI management. It lets debugfs users select CRTC or DPRX CRC sources, configures DC stream CRC generation, coordinates vblank references, and reports CRC values to DRM.

With `CONFIG_DRM_AMD_SECURE_DISPLAY`, it also maintains PHY ID mappings, forwards ROI windows to DMUB/DC, and notifies the PSP trusted application to consume ROI CRCs.

## Important APIs and Data Structures

Public debugfs-facing functions are `amdgpu_dm_crtc_get_crc_sources`, `amdgpu_dm_crtc_verify_crc_source`, `amdgpu_dm_crtc_configure_crc_source`, `amdgpu_dm_crtc_set_crc_source`, and `amdgpu_dm_crtc_handle_crc_irq`.

Secure-display public functions are `amdgpu_dm_crc_window_is_activated`, `amdgpu_dm_crtc_handle_crc_window_irq`, and `amdgpu_dm_crtc_secure_display_create_contexts`.

`pipe_crc_sources` maps user strings to sources: `none`, `crtc`, `crtc dither`, `dprx`, `dprx dither`, and `auto`. `dm_parse_crc_source`, `dm_is_crc_source_crtc`, `dm_is_crc_source_dprx`, and `dm_need_crc_dither` provide local source interpretation.

Secure-display state comes from `amdgpu_dm_crc.h`: `secure_display_context`, `secure_display_crtc_context`, `phy_id_mapping`, `crc_window_param`, `crc_info`, and `crc_data`.

Important external structures include `struct drm_crtc`, `struct dm_crtc_state`, `struct amdgpu_crtc`, `struct dc_stream_state`, `struct amdgpu_dm_connector`, and PSP secure-display command structures.

## Control Flow

CRC source selection begins in `amdgpu_dm_crtc_set_crc_source`. It parses the requested string, locks the CRTC, waits for any outstanding hardware commit to finish, determines whether the transition enables or disables CRC capture, resolves DP AUX for DPRX sources, takes or releases a vblank reference, resets secure-display windows when applicable, configures DC through `amdgpu_dm_crtc_configure_crc_source`, starts or stops DP CRC for DPRX sources, updates `acrtc->dm_irq_params.crc_src`, and resets the CRTC CRC skip count.

`amdgpu_dm_crtc_configure_crc_source` requires an active stream. It disables PSR or Replay where needed, prevents eDP Replay while CRC is enabled, selects CRC polynomial mode on supported DCN versions, calls `dc_stream_configure_crc` for CRTC CRC sources, and changes dither/dynamic expansion based on whether the selected source includes dither.

`amdgpu_dm_crtc_handle_crc_irq` runs from vblank handling. It exits if CRC is disabled, skips the first two frames after enablement, reads RGB CRC values with `dc_stream_get_crc` for CRTC sources, and reports them through `drm_crtc_add_crc_entry`.

Under secure display, `update_phy_id_mapping` collects connected connectors, sorts them by encoder hardware instance and MST topology/RAD, and stores deterministic PHY ID mapping. `get_phy_id` resolves a connector to that stored ID.

Secure-display window handling in `amdgpu_dm_crtc_handle_crc_window_irq` runs on vline/CRC-window IRQ context. It validates that CRTC CRC is enabled and window capture is active, updates ROI state, optionally schedules work to forward ROI to DMUB/DC, reads per-window CRCs, schedules PSP TA notification in legacy mode, and updates protected CRC frame counters under locks.

Deferred secure-display work is split between `amdgpu_dm_forward_crc_window`, which forwards ROI rectangles under `dc_lock`, and `amdgpu_dm_crtc_notify_ta_to_read`, which invokes PSP secure-display TA commands under the PSP secure-display mutex.

## Dependencies

The file includes DRM CRTC and vblank headers, AMDGPU core headers, `amdgpu_dm.h`, `dc.h`, `amdgpu_securedisplay.h`, `amdgpu_dm_psr.h`, and `amdgpu_dm_replay.h`.

It depends on DRM debugfs CRC hooks, DRM vblank reference management, DP AUX CRC helpers, CRTC commit synchronization, AMD DC stream CRC/dither APIs, PSR/Replay control helpers, and PSP secure-display commands.

Large sections are compiled only when `CONFIG_DRM_AMD_SECURE_DISPLAY` is enabled. The normal DRM CRC hooks are declared only under `CONFIG_DEBUG_FS` through the header.

## Integration Points

`amdgpu_dm_crtc.c` installs the CRC hooks into `drm_crtc_funcs` and calls `amdgpu_dm_crc_window_is_activated` when deciding whether PSR/Replay may enter self-refresh.

The CRTC vblank path must call `amdgpu_dm_crtc_handle_crc_irq` for DRM CRC reporting, and secure-display IRQ paths must call `amdgpu_dm_crtc_handle_crc_window_irq`.

`amdgpu_dm.h` provides the display manager, connector, and CRTC state structures used here. `amdgpu_dm_crc.h` exposes the source enum and secure-display structures.

The DP connector path provides AUX objects for DPRX CRC. The PSR/Replay paths are explicitly controlled to prevent CRC capture from conflicting with display self-refresh.

## Risks

CRC source transitions are asynchronous with commits. The function waits for the current commit's `hw_done`, but incorrect synchronization could still race with stream replacement or connector state changes.

DPRX CRC requires a DP/eDP connector and a valid AUX object. Non-DP connectors, writeback connectors, and missing connector state cause `-EINVAL`.

The stop-DPRX branch checks `dm_is_crc_source_dprx(source)` while disabling with `source == NONE`; that condition does not describe the previous DPRX source. This is a risk area to verify against intended behavior, although no change was made here.

Secure-display PHY mapping assumes the connector configuration is static after probing. Hotplug or MST topology changes could invalidate mapping unless update ordering is controlled.

Secure-display paths use both `event_lock` and a separate `crc_info.lock`. Incorrect lock ordering or copying stale ROI/CRC data could produce inconsistent TA notifications.

CRC values skip the first two frames after enablement. Tests expecting immediate CRC output must account for this deliberate warm-up.

## Test and Build Signals

Build coverage should include `CONFIG_DEBUG_FS` enabled/disabled and `CONFIG_DRM_AMD_SECURE_DISPLAY` enabled/disabled, since the header maps functions to `NULL` or no-op macros when features are absent.

DRM debugfs CRC tests should verify source parsing, `values_cnt == 3`, CRTC CRC enable/disable, dither and non-dither variants, first-two-frame skipping, and `drm_crtc_add_crc_entry` output.

DPRX tests require DP/eDP hardware with AUX CRC support and should validate start/stop behavior across enable and disable transitions.

Secure-display tests should validate ROI updates, multi-ROI support, frame-count reset/overflow behavior, PSP TA command invocation, and PSR/Replay exclusion while CRC windows are active.
