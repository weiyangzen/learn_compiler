# Research: sources/linux/drivers/gpu/drm/display/drm_dp_aux_bus.c

## Purpose

This file implements the DisplayPort AUX endpoint bus used to model devices, primarily eDP panels, that sit behind a `struct drm_dp_aux` channel. It lets endpoint drivers bind as bus devices and perform AUX transactions through their parent DP controller.

## Important APIs/Data Structures

The core bus is `dp_aux_bus_type`. Endpoint devices use `struct dp_aux_ep_device`, wrapped internally by `struct dp_aux_ep_device_with_data` to store a `done_probing()` callback. Endpoint drivers use `struct dp_aux_ep_driver` and register through `__dp_aux_dp_driver_register()` and `dp_aux_dp_driver_unregister()`.

Public population APIs are `of_dp_aux_populate_bus()`, `of_dp_aux_depopulate_bus()`, and `devm_of_dp_aux_populate_bus()`. Device attributes include a `modalias` attribute generated from the Open Firmware node.

## Control Flow

The bus registers at subsys init. Population checks that the AUX channel was initialized, finds an `aux-bus` child under `aux->dev->of_node`, selects the first available child, marks it populated, allocates an endpoint device, attaches it to the DP AUX bus, and registers it.

When a driver probes, the bus attaches the device to its PM domain, calls the endpoint driver's `probe()`, then optionally calls `done_probing(aux)`. If `done_probing()` returns `-EPROBE_DEFER`, the bus converts that to `-EINVAL` because deferring the panel after successful endpoint probe is not supported. Removal and shutdown delegate to endpoint driver callbacks and detach PM domains.

## Dependencies

The implementation depends on Open Firmware device nodes, Linux driver core bus/device APIs, PM domains, runtime PM support, and DRM DP AUX helper definitions. The Kconfig symbol requires `DRM` and `OF`.

## Integration Points

DP/eDP controller drivers call the populate API after `drm_dp_aux_init()`, optionally with a callback to learn when the panel endpoint has probed. Panel or endpoint drivers register as DP AUX endpoint drivers and match by OF compatible strings. The devm wrapper ties depopulation to `aux->dev`.

## Risks

Only one available child endpoint is populated, matching the current eDP panel use case. Incorrect OF population flags can block reprobe or create duplicate devices. `done_probing()` must not defer. Controllers must depopulate the bus or use the devm wrapper to avoid stale endpoint devices.

## Test/Build Signals

Build signals require `CONFIG_DRM_DISPLAY_DP_AUX_BUS`. Runtime signals include a registered `dp-aux` bus, an endpoint device named from the AUX parent, correct OF modalias uevents, successful PM-domain attach/detach around endpoint probe/remove, and clean depopulation clearing `OF_POPULATED`.
