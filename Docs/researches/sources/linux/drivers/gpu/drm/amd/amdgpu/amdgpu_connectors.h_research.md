# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_connectors.h

## Purpose

This header declares the public connector helpers implemented by `amdgpu_connectors.c`. It is the narrow interface used by AMDGPU display enumeration, hotplug, and mode-setting code to create connectors and query connector capabilities without exposing the implementation's connector-type-specific callbacks.

## Important APIs and Data Structures

- `amdgpu_connector_hotplug(struct drm_connector *connector)` handles HPD-side connector events and DP retraining decisions.
- `amdgpu_connector_get_monitor_bpc(struct drm_connector *connector)` reports the effective monitor bits-per-channel after EDID and HDMI clock constraints.
- `amdgpu_connector_encoder_get_dp_bridge_encoder_id(struct drm_connector *connector)` reports known external DP bridge encoder IDs.
- `amdgpu_connector_is_dp12_capable(struct drm_connector *connector)` checks whether the connector/encoder combination can support DP 1.2/HBR2.
- `amdgpu_connector_add(...)` creates and registers one DRM connector using ATOM connector metadata, I2C routing, HPD, and router data.

The header references DRM connector types plus AMDGPU device, I2C bus, HPD, and router structures that are defined elsewhere in the driver.

## Control Flow

This file has no executable control flow. Its declarations allow the display initialization path to call `amdgpu_connector_add()`, allow hotplug code to call `amdgpu_connector_hotplug()`, and allow mode/encoder code to query BPC and DP bridge/capability status.

## Dependencies

The header assumes prior visibility of `struct drm_connector`, `struct amdgpu_device`, `struct amdgpu_i2c_bus_rec`, `struct amdgpu_hpd`, and `struct amdgpu_router`. It does not include those definitions itself, so including translation units must include the broader AMDGPU/DRM headers first or indirectly.

## Integration Points

- Included by legacy AMDGPU display initialization and ATOM display code.
- Couples connector construction to BIOS connector records, I2C buses, HPD pins, and router objects.
- Supports mode-setting decisions that need connector BPC and DP bridge awareness.

## Risks

- Because the header exposes raw pointer arguments and has no local type includes, include order matters.
- Changes to `amdgpu_connector_add()` parameters require synchronized updates to BIOS/display enumeration callers.
- The interface is legacy-display-specific; AMD DC paths may not use this surface in the same way.

## Test and Build Signals

- Build failures will show missing type declarations if include order changes.
- Link failures identify mismatches with `amdgpu_connectors.c` exported functions.
- Runtime validation is indirect through connector creation, hotplug, and display mode probing.
