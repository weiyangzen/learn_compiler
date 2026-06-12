# Research: sources/linux/drivers/gpu/drm/radeon/radeon_audio.c

## Purpose

This file implements the common HDMI/DisplayPort audio control layer for radeon display hardware. It selects per-ASIC audio function tables, manages audio pins/endpoints, reacts to connector detection, programs audio infoframes and ACR timing during mode set, controls audio DPMS/mute state, and exposes DRM audio-component ELD data to the HDA audio driver.

## Important APIs/Data Structures

- Public lifecycle and mode APIs: `radeon_audio_init()`, `radeon_audio_detect()`, `radeon_audio_fini()`, `radeon_audio_mode_set()`, and `radeon_audio_dpms()`.
- Register endpoint APIs: `radeon_audio_endpoint_rreg()` and `radeon_audio_endpoint_wreg()`.
- Pin and clock helpers: `radeon_audio_get_pin()` and `radeon_audio_decode_dfs_div()`.
- Audio-component lifecycle APIs: `radeon_audio_component_init()` and `radeon_audio_component_fini()`.
- Function tables include `radeon_audio_basic_funcs` for low-level endpoint access/enable and `radeon_audio_funcs` for HDMI/DP programming operations. The file instantiates R600, DCE3.2, DCE4, and DCE6 variants.
- Runtime pin state is held in `rdev->audio.pin[]`, with per-pin channel/rate/sample/status fields, endpoint offsets, IDs, and connection state.

## Control Flow

- `radeon_audio_init()` exits if audio is disabled or unsupported, computes the number of hardware pins by DCE generation, initializes each pin's cached audio state and endpoint offset, chooses function tables, and disables all pins until display detection enables one.
- `radeon_audio_detect()` runs during connector probing. It ignores non-digital encoders, selects DP or HDMI audio function tables based on connector type and DP sink type, assigns a pin when the sink advertises audio, enables the pin, or disables and clears it when disconnected/no-audio.
- HDMI mode set mutes audio, writes speaker allocation and SAD registers from EDID, writes latency fields, sets DTO, VBI packet, color depth, ACR values, audio packet, selected pin, AVI infoframe, and finally unmutes.
- DP mode set writes EDID-derived audio capability state, uses the display VCO-derived DTO clock, writes audio and AVI packets, and selects the pin.
- ACR selection uses predefined N/CTS values for common pixel clocks, otherwise `radeon_audio_calc_cts()` computes reduced fractions and warns if values are out of spec.
- Audio component binding installs `drm_audio_component_ops`. HDA callers use `get_eld` to find the connector associated with a pin and copy the connector ELD under `eld_mutex`.

## Dependencies

- Depends on DRM mode, EDID, ELD, and HDMI infoframe helpers such as `drm_edid_to_sad()`, `drm_edid_to_speaker_allocation()`, `drm_hdmi_avi_infoframe_from_display_mode()`, and `drm_eld_size()`.
- Uses Linux component framework and device links to connect the DRM device with the HDA audio component.
- Calls ASIC-specific audio helpers from DCE/R600/Evergreen modules, including AFMT register writers, DTO setters, packet setters, mute functions, and endpoint read/write routines.
- Uses radeon display objects and helpers such as `radeon_encoder_is_digital()`, `radeon_get_connector_for_encoder()`, `radeon_dp_getsinktype()`, and `rdev->clock.vco_freq`.

## Integration Points

- Connector detection drives pin assignment and enable/disable state, and mode-setting drives all HDMI/DP audio packet programming.
- The audio component bridge provides ELD data to the HDA codec driver and notifies pin ELD changes with `pin_eld_notify()`.
- ASIC-specific AFMT/HDMI/DP files provide the actual register programming behind the function tables selected here.
- The global/module `radeon_audio` setting and DCE support check gate whether this layer is active at all.

## Risks

- Pin sharing is subtle: `radeon_audio_enable()` counts encoders using a pin and avoids disabling it when another encoder still shares it.
- Many operations are optional function-table callbacks; missing callback checks would crash older ASIC paths.
- EDID-derived SAD/speaker allocation data can be absent or invalid. The code handles negative/zero counts, but incorrect connector association would program wrong audio capabilities.
- HDMI infoframe packing failures abort the final unmute path in HDMI mode set after audio was muted, so callers must handle mode-set failures carefully.
- Audio component state is protected by `component_mutex`; changes to binding/notification without the mutex risk races with HDA callbacks.

## Test/Build Signals

- Build signal: requires DRM audio component, EDID/ELD, HDMI infoframe, and all referenced ASIC audio helper symbols.
- Probe signal: supported DCE2+ hardware should initialize `rdev->audio.enabled`, select function tables, and disable all pins initially.
- Runtime signal: connecting HDMI/DP sinks with and without audio should assign/clear pins, update ELD, and call HDA pin notifications.
- Mode-set signal: HDMI/DP modes with audio should program SAD, speaker allocation, DTO, ACR/audio packets, and mute/unmute without errors.
- Failure signal: logs for missing SAD data, AVI infoframe creation/packing failures, or abnormal calculated ACR values indicate audio setup problems.
