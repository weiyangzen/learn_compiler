# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_connectors.c

## Purpose

This file implements legacy AMDGPU DRM connector handling for VGA, DVI, HDMI, DisplayPort, eDP, and LVDS outputs. It is responsible for connector creation, EDID discovery, hotplug handling, connector-specific mode validation, encoder selection, display property handling, and DP AUX registration. It sits on the display-probing side of the driver and converts ATOM BIOS connector metadata into DRM connector objects with the correct helper callbacks and properties.

## Important APIs and Data Structures

- `amdgpu_connector_add()` is the main construction API. It allocates `struct amdgpu_connector`, chooses connector funcs/helpers based on connector type and DP bridge status, wires DDC/AUX, assigns HPD polling, attaches properties, and initializes DP subconnector metadata where relevant.
- `amdgpu_connector_hotplug()` handles HPD polarity updates and retrains DisplayPort links for active DP sinks when link training is needed.
- `amdgpu_connector_get_monitor_bpc()` derives bits-per-channel from EDID/display info and clamps HDMI deep color based on TMDS clock limits and the `amdgpu_deep_color` module parameter.
- Connector helper callbacks include `*_get_modes`, `*_mode_valid`, and `*_best_encoder` variants for LVDS, VGA, DVI/HDMI, DP, and eDP.
- Connector funcs include detect, DPMS, fill modes, property setting, force, late registration, unregister, and destroy hooks.
- Internal state is mainly in `struct amdgpu_connector`, `struct amdgpu_connector_atom_dig`, `struct amdgpu_encoder`, and DRM's `struct drm_connector` / `struct drm_encoder`.

## Control Flow

Connector creation starts in `amdgpu_connector_add()`: it first merges duplicate connector IDs, detects shared DDC buses, checks whether a compatible encoder is a DP bridge, allocates connector-private state, then follows a large connector-type switch. Analog connectors receive VGA helpers and load-detect support; DVI/HDMI connectors use DVI helpers and digital/analog encoder selection; DP/eDP connectors allocate digital private state, set AUX capability, and use DP detection/mode helpers. Final setup chooses HPD versus polling and initializes DP AUX/subconnector support.

Detection callbacks acquire runtime PM when not running from the poll worker, probe DDC or HPD, update cached EDID, decide whether the sink is digital or analog, and write ATOM BIOS scratch registers through `amdgpu_connector_update_scratch_regs()`. DP detection additionally reads sink type, DPCD, bridge DDC, and DP subconnector properties. Mode discovery uses cached EDID when available, hardcoded BIOS EDID for internal panels as fallback, and native-panel modes plus common scaled modes for LVDS/eDP.

Property callbacks update coherent mode, audio, dithering, underscan, load detection, and scaling mode. When a property affects active mode programming, `amdgpu_connector_property_change_mode()` reprograms the current CRTC mode.

## Dependencies

This file depends heavily on DRM connector helpers, DRM EDID helpers, DP helpers, runtime PM, ATOM BIOS display helpers, AMDGPU I2C routing, HPD helpers, encoder helpers, and display globals such as `amdgpu_audio` and `amdgpu_deep_color`. It also relies on device fields under `adev->mode_info`, `adev->clock`, and display encoder private state.

## Integration Points

- Called during display device enumeration to instantiate DRM connectors.
- Used by hotplug work and DRM polling through connector detect callbacks.
- Feeds modes into DRM userspace probing via `drm_helper_probe_single_connector_modes`.
- Coordinates with ATOM BIOS encoders for scratch register updates, panel power, DP DPCD access, bridge DDC setup, and link training.
- Exposes DRM properties visible to userspace display configuration tools.

## Risks

- Detection is hardware-sensitive: shared DDC, broken EDID, delayed HPD/DDC contact, DP bridge behavior, and passive DP adapters all have special cases.
- Runtime PM and HPD/polling paths must remain balanced to avoid suspended-register access or power leaks.
- Cached EDID lifetime is manual and must be freed on destroy and when reprobing.
- DP/eDP panel power sequencing must avoid reading AUX/DDC while the panel is off.
- The snapshot contains duplicated statements in a few places, such as repeated local declarations or duplicated branches, which would be build signals in a normal kernel tree and should be checked against the authoritative source before modifying logic.

## Test and Build Signals

- Compile coverage should include `CONFIG_DRM_AMDGPU` display paths and legacy ATOM display support.
- Runtime signals include successful connector enumeration in `modetest`, correct HPD connect/disconnect events, valid EDID/mode lists for VGA/DVI/HDMI/DP/eDP/LVDS, and no runtime PM imbalance warnings.
- Display-specific validation should exercise shared-DDC boards, DP bridges, passive DP adapters, eDP panels with panel power toggling, HDMI deep color modes, and DVI-I analog/digital detection.
- Kernel logs from `DRM_DEBUG_KMS` and connector-specific error messages are useful for diagnosing DDC and mode validation failures.
