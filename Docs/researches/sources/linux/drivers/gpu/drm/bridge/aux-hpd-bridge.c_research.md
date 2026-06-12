# Research: sources/linux/drivers/gpu/drm/bridge/aux-hpd-bridge.c

## Purpose
This file implements an auxiliary-bus-backed terminal DisplayPort HPD bridge. It creates a simple DRM bridge that advertises HPD support and lets a provider notify DRM bridge hotplug status changes through the auxiliary device.

## Important APIs/Data Structures
- `devm_drm_dp_hpd_bridge_alloc()` allocates and initializes an auxiliary device.
- `devm_drm_dp_hpd_bridge_add()` adds the allocated auxiliary device.
- `drm_dp_hpd_bridge_register()` combines allocation and add, returning the bridge device.
- `drm_aux_hpd_bridge_notify()` calls `drm_bridge_hpd_notify()` for the created bridge.
- `struct drm_aux_hpd_bridge_data` stores the DRM bridge and device.
- The auxiliary ID table maps `dp_hpd_bridge` to `DRM_MODE_CONNECTOR_DisplayPort`.

## Control Flow
Allocation creates an auxiliary device named `dp_hpd_bridge`, assigns an ID, stores the bridge node in platform data, copies the parent OF node, initializes the device, and registers devm cleanup for uninit. Add registers the auxiliary device and installs devm cleanup for delete. Probe allocates bridge data, points `bridge.of_node` at platform data, sets `DRM_BRIDGE_OP_HPD`, sets the connector type from ID data, marks passthrough format allowances, stores drvdata, and adds the bridge.

Attach is intentionally minimal: it succeeds only with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`. Notifications look up auxiliary drvdata and send HPD status to the bridge when probe has completed.

## Dependencies
- Linux auxiliary bus, OF node, module, and devm APIs.
- DRM bridge APIs and public AUX bridge header.

## Integration Points
- Parent drivers use the exported alloc/add/register helpers to create a DP HPD bridge device.
- Parent drivers call `drm_aux_hpd_bridge_notify()` when hardware HPD status changes.
- DRM bridge consumers see a terminal DisplayPort bridge with HPD operations.

## Risks
- Notification before auxiliary probe has set driver data is ignored.
- The bridge does not create a connector and requires no-connector attach semantics.
- OF node references are held in both platform data and device OF node and must be released correctly.
- The kernel-doc text contains an "HDP" typo, but behavior is HPD.

## Test/Build Signals
- Build requires auxiliary bus and DRM bridge support.
- Runtime success is auxiliary-device probe, bridge registration with `DRM_BRIDGE_OP_HPD`, and visible HPD notifications through DRM.
- Failures are returned from ID allocation, auxiliary init/add, and devm cleanup registration.
