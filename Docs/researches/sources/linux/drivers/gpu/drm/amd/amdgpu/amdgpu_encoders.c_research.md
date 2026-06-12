# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_encoders.c

## Purpose
This file contains legacy display encoder helper logic for linking AMDGPU encoders to connectors, selecting active devices, finding bridge encoders, fixing panel modes, and determining dual-link requirements for digital outputs.

## Important APIs and Data Structures
Important functions include `amdgpu_link_encoder_connector()`, `amdgpu_encoder_set_active_device()`, `amdgpu_get_connector_for_encoder()`, `amdgpu_get_connector_for_encoder_init()`, `amdgpu_get_external_encoder()`, `amdgpu_encoder_get_dp_bridge_encoder_id()`, `amdgpu_panel_mode_fixup()`, and `amdgpu_dig_monitor_is_duallink()`. The file uses `struct drm_encoder`, `struct drm_connector`, `struct amdgpu_encoder`, `struct amdgpu_connector`, and ATOM device masks.

## Control Flow
Connector/encoder linking iterates DRM connector and encoder lists, matching AMDGPU device masks and attaching compatible encoders. Active-device selection finds the connector currently driven by an encoder and intersects device masks. Lookup helpers return a connector based on active or initialization masks. Panel fixup copies native-mode timing relationships into an adjusted mode. Dual-link detection inspects connector type, HDMI capability, DP sink type, and pixel clock thresholds.

## Dependencies
The file depends on DRM mode config lists, AMDGPU connector/encoder wrappers, ATOM object IDs, display helpers, and ATOMBIOS backlight initialization.

## Integration Points
Mode-setting setup calls the link helper after connectors and encoders are created. Backlight initialization for LCD-capable encoders records `adev->mode_info.bl_encoder`. Bridge ID lookup is used by DP bridge handling. Dual-link decisions affect DVI/HDMI clocking and link programming.

## Risks
Mask mismatches can attach the wrong encoder or fail to expose a valid connector. `amdgpu_dig_monitor_is_duallink()` assumes a connector is found before dereferencing; callers must ensure encoder/connector setup is valid. Pixel-clock thresholds are legacy protocol assumptions and must remain aligned with HDMI/DVI behavior.

## Test and Build Signals
Build signals are display-enabled AMDGPU configurations using non-DC or ATOMBIOS paths. Runtime signals include correct connector enumeration, backlight availability on panels, successful modesets for LCD/DVI/HDMI/DP, and no null dereferences during hotplug or early mode initialization.
