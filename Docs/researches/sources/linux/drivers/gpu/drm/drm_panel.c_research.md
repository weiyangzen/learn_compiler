# Research: sources/linux/drivers/gpu/drm/drm_panel.c

## Purpose

This file implements the DRM panel registry and helper lifecycle for display panel drivers. It provides panel initialization, global lookup, prepare/enable and disable/unprepare sequencing, backlight integration, reference-counted devm allocation, Device Tree orientation lookup, and a follower API for devices such as touchscreens that must be power-sequenced with a panel.

## Important APIs/Data Structures

Exported panel lifecycle APIs include `drm_panel_init()`, `drm_panel_add()`, `drm_panel_remove()`, `drm_panel_prepare()`, `drm_panel_unprepare()`, `drm_panel_enable()`, `drm_panel_disable()`, `drm_panel_get_modes()`, `drm_panel_get()`, `drm_panel_put()`, `__devm_drm_panel_alloc()`, and, when backlight support is reachable, `drm_panel_of_backlight()`.

Device Tree and firmware APIs include `of_drm_find_panel()` and `of_drm_get_panel_orientation()` under `CONFIG_OF`, plus internal fwnode-based lookup for follower devices. Follower APIs include `drm_is_panel_follower()`, `drm_panel_add_follower()`, `drm_panel_remove_follower()`, and `devm_drm_panel_add_follower()`.

The key state lives in `struct drm_panel`: list node, `dev`, `funcs`, connector type, `prepared`, `enabled`, `backlight`, `followers`, `follower_lock`, `refcount`, and allocation container pointer. Global state is `panel_list` protected by `panel_lock`.

## Control Flow

Drivers initialize panel objects with `drm_panel_init()` or allocate embedding containers with `__devm_drm_panel_alloc()`. Allocation requires non-NULL panel funcs, initializes a kref, registers a devm action that puts the panel, and then calls `drm_panel_init()`. `drm_panel_add()` inserts the panel into the global list, while `drm_panel_remove()` removes it.

Power sequencing is state guarded. `drm_panel_prepare()` rejects NULL or already-prepared panels, locks `follower_lock`, calls the driver's `prepare()` hook if present, marks the panel prepared, then notifies followers through `panel_prepared()`. `drm_panel_unprepare()` calls follower `panel_unpreparing()` callbacks first, then the driver's `unprepare()`, and clears `prepared` on success.

Display enable sequencing mirrors that flow. `drm_panel_enable()` calls the driver's `enable()`, marks the panel enabled, enables the optional backlight, and notifies followers through `panel_enabled()`. `drm_panel_disable()` notifies followers with `panel_disabling()`, disables the backlight, calls the driver's `disable()`, and clears `enabled`.

Mode probing is a thin wrapper around `panel->funcs->get_modes()`, returning zero if there is no panel, hook, or positive mode count. References use `kref_get()` and `kref_put()`, with final free releasing the allocation container.

Panel lookup by OF node checks device availability and scans `panel_list`; missing available panels return `-EPROBE_DEFER`. Orientation lookup reads the Device Tree `rotation` property and maps 0/90/180/270 to DRM panel orientation enums, treating a missing property as unknown orientation.

Follower registration finds the panel referenced by the follower device's `"panel"` property, takes a device reference on the panel device, adds the follower under `follower_lock`, and immediately catches the follower up with current prepared/enabled state. Removal performs the reverse notifications if the panel is currently enabled/prepared, deletes the follower list node, and drops the device reference.

## Dependencies

The file depends on Linux device, list, mutex, kref, devm action, fwnode, OF, module, and backlight infrastructure. DRM dependencies are panel public headers, CRTC/connector types, print helpers, and the `drm_panel_funcs` / `drm_panel_follower_funcs` callback contracts.

Conditional sections depend on `CONFIG_OF` and `CONFIG_BACKLIGHT_CLASS_DEVICE` reachability. Backlight binding is resolved through `devm_of_find_backlight()`.

## Integration Points

Panel drivers call this file to publish panel devices to bridge, encoder, or display drivers. Display drivers use the global registry to defer probing until panels exist, call prepare/enable during modeset activation, call disable/unprepare during shutdown, and query modes through the panel callback.

The follower API integrates non-DRM devices that depend on panel power state. It uses firmware `"panel"` references rather than requiring those devices to know the panel implementation. Backlight integration lets panel drivers delegate automatic backlight enable/disable to the common panel lifecycle.

## Risks

Prepare/enable functions are documented as unable to fail from the caller perspective, but this implementation stops state transitions when driver hooks return errors and only logs follower failures. Callers must handle the fact that a failed prepare/enable leaves state unchanged without a returned error.

The global panel registry returns raw panel pointers from lookup without incrementing the panel kref, so lifetime correctness relies on normal probe/remove ordering and external references. Follower registration takes a device reference on `panel->dev`, not a panel kref.

The follower callbacks are invoked while holding `panel->follower_lock`. Callback implementations must avoid re-entering follower registration/removal paths or taking incompatible locks. Repeated disable/unprepare calls emit warnings because shutdown ordering mistakes are common and observable.

## Test/Build Signals

Build signals include successful compilation with and without `CONFIG_OF` and reachable backlight support. Exported symbols should satisfy panel, bridge, touchscreen, and display drivers.

Runtime signals include panel lookup returning `-EPROBE_DEFER` until probe, valid mode counts from `get_modes()`, correct prepare/enable and disable/unprepare ordering, backlight devices toggling with panel enable state, follower callbacks catching up when registered after a panel is already active, and no warnings for duplicate lifecycle calls during normal modeset paths.
