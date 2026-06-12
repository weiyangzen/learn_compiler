# Research: sources/linux/include/drm/bridge/aux-bridge.h

## Purpose
This header declares helpers for registering DRM DP AUX and HPD bridge devices, with stubs for disabled bridge support.

## Important APIs and Data Structures
Functions include `drm_aux_bridge_register()`, `devm_drm_dp_hpd_bridge_alloc()`, `devm_drm_dp_hpd_bridge_add()`, `drm_dp_hpd_bridge_register()`, and `drm_aux_hpd_bridge_notify()`. The interface uses parent devices, device-tree nodes, auxiliary devices, and DRM connector status values.

## Control Flow
Drivers register an AUX bridge or allocate/add a managed HPD bridge, notify hotplug status changes, and rely on devm cleanup for managed objects. If the relevant config is disabled, stubs return success, null, `ERR_PTR(-EOPNOTSUPP)`, or do nothing as appropriate.

## Dependencies
The header depends on DRM connector definitions and auxiliary-device/device-node forward declarations.

## Integration Points
DisplayPort bridge drivers use this interface to expose HPD and AUX functionality through auxiliary devices and bridge chains.

## Risks
Config stubs have mixed return conventions, so callers must check null and error pointers correctly. HPD notifications must be synchronized with connector state to avoid missed hotplug events.

## Test and Build Signals
Signals include builds with bridge support enabled/disabled, auxiliary device registration, HPD notification tests, devm cleanup on probe failure, and connector status updates.
