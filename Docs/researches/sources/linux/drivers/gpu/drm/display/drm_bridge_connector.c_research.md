# Research: sources/linux/drivers/gpu/drm/display/drm_bridge_connector.c

## Purpose

This file implements a generic DRM connector backed by a chain of DRM bridges. It lets display controller drivers create one connector for a bridge pipeline while delegating detection, EDID, mode enumeration, HPD, HDMI state, HDMI audio, CEC, and content-protection support to the appropriate bridge in the chain.

## Important APIs/Data Structures

The central structure is `struct drm_bridge_connector`, which embeds `struct drm_connector` and stores the encoder plus retained bridge references for EDID, HPD, detect, modes, HDMI, HDMI audio, DP audio, and HDMI CEC roles. The exported API is `drm_bridge_connector_init()`.

Important callback tables include `drm_bridge_connector_funcs`, `drm_bridge_connector_helper_funcs`, `drm_bridge_connector_hdmi_funcs`, `drm_bridge_connector_hdmi_audio_funcs`, and `drm_bridge_connector_hdmi_cec_funcs`. The implementation uses bridge operation flags such as `DRM_BRIDGE_OP_EDID`, `DRM_BRIDGE_OP_HPD`, `DRM_BRIDGE_OP_DETECT`, `DRM_BRIDGE_OP_MODES`, `DRM_BRIDGE_OP_HDMI`, `DRM_BRIDGE_OP_HDMI_AUDIO`, `DRM_BRIDGE_OP_DP_AUDIO`, `DRM_BRIDGE_OP_HDMI_CEC_NOTIFIER`, and `DRM_BRIDGE_OP_HDMI_CEC_ADAPTER`.

## Control Flow

Initialization allocates a managed connector, registers a managed cleanup action, then scans the encoder bridge chain. During the scan it tightens connector capabilities, records the furthest bridge that can provide EDID/modes/HPD/detect, enforces a single provider for HDMI/audio/CEC roles, validates required bridge callbacks, copies HDMI format limits, finds DDC and panel orientation data, and captures the last bridge type as the connector type.

After scanning, the connector is initialized through HDMI-specific or generic DRM connector init. Optional HDMI audio, HDMI CEC notifier, HDMI CEC adapter, content-protection, helper callbacks, polling mode, and panel orientation are then attached. Runtime connector callbacks delegate detect, force, modes, mode validation, atomic HDMI checks, infoframe writes, audio startup/prepare/shutdown/mute, and CEC operations to the selected bridge.

## Dependencies

The file depends on DRM bridge, connector, EDID, atomic state, probe helper, managed allocation, HDMI helper, HDMI audio helper, HDMI CEC helper, HDMI state helper, and optional Open Firmware support for connector firmware nodes. Content-protection attachment depends on `CONFIG_DRM_DISPLAY_HDCP_HELPER` availability.

## Integration Points

Display controller drivers call `drm_bridge_connector_init()` after building a bridge chain that uses `DRM_BRIDGE_ATTACH_NO_CONNECTOR`. Bridge drivers integrate by setting `bridge->ops`, `bridge->type`, function pointers, audio fields, HDMI vendor/product fields, CEC fields, DDC adapter, panel status, and HDCP support. KMS userspace sees the resulting `struct drm_connector`.

## Risks

Bridge metadata must be complete and consistent. Missing mandatory HDMI infoframe callbacks, multiple bridges claiming exclusive HDMI/audio/CEC roles, or an unknown final connector type fail initialization. Runtime detect and HPD paths update connector status and notify all bridges, so incorrect bridge callbacks can produce stale status or duplicate hotplug behavior. EDID and HDMI state handling differ depending on whether an HDMI bridge is present.

## Test/Build Signals

Build requires `CONFIG_DRM_BRIDGE_CONNECTOR` inside `DRM_DISPLAY_HELPER`. Runtime signals include successful connector registration, correct polling flags for HPD or detect bridges, EDID modes appearing from the selected bridge, HDMI properties and infoframes functioning when HDMI support is present, audio codec registration for HDMI/DP audio bridges, and CEC notifier or adapter registration for CEC-capable bridges.
