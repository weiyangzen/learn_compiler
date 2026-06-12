# Research: sources/linux/include/drm/display/drm_dp_aux_bus.h

## Purpose
This header defines the Linux device-bus interface for devices reachable over a DisplayPort AUX channel, especially eDP panels or other AUX endpoints described in device tree.

## Important APIs/data structures
- `struct dp_aux_ep_device` embeds a normal `struct device` and stores the associated `struct drm_dp_aux *`.
- `struct dp_aux_ep_driver` provides endpoint `probe`, `remove`, and `shutdown` callbacks plus the embedded `device_driver`.
- `to_dp_aux_ep_dev()` and `to_dp_aux_ep_drv()` convert generic device/driver pointers to AUX endpoint types.
- `of_dp_aux_populate_bus()`, `of_dp_aux_depopulate_bus()`, and `devm_of_dp_aux_populate_bus()` create/remove endpoint devices from device tree.
- Deprecated wrappers `of_dp_aux_populate_ep_devices()`, `devm_of_dp_aux_populate_ep_devices()`, and `of_dp_aux_depopulate_ep_devices()` preserve older caller behavior.
- `dp_aux_dp_driver_register()`, `__dp_aux_dp_driver_register()`, and `dp_aux_dp_driver_unregister()` register/unregister endpoint drivers.

## Control flow
An AUX provider calls a populate helper after initializing its `drm_dp_aux`. The helper creates endpoint devices for child nodes and may call a completion callback after probing. Endpoint drivers register with the AUX bus and receive probe/remove/shutdown callbacks. Devm population ties cleanup to device lifetime; explicit depopulate removes devices manually.

## Dependencies
The header includes Linux device and module device-table headers. It uses `struct drm_dp_aux` by pointer without including its full definition. Registration uses `THIS_MODULE` through the `dp_aux_dp_driver_register()` macro.

## Integration points
This bus connects DP AUX controller drivers, OF-described AUX children, panel drivers, and other endpoint drivers. It is commonly used by eDP systems where panel communication and power sequencing are mediated through AUX.

## Risks
The deprecated wrappers translate `-ENODEV` to success, so old and new APIs differ in empty-child behavior. Endpoint drivers must tolerate AUX transfer failures when panels are not powered or HPD is low. Bus population must be ordered after AUX initialization and before endpoint access.

## Test/build signals
Build signals include endpoint drivers registering through the macro and no missing `drm_dp_aux` declarations. Runtime signals include device-tree child devices appearing on the AUX bus, endpoint probe callbacks firing, devm cleanup or explicit depopulate working, and stable panel probing over AUX.
