# Research: sources/linux/include/drm/drm_panel.h

## Purpose
`drm_panel.h` defines the common DRM panel abstraction for fixed display panels, including panel lifecycle callbacks, panel registry operations, follower notifications, reference counting, and optional backlight and device-tree helpers.

## Important APIs/Data Structures
Key structures are `struct drm_panel_funcs`, `struct drm_panel_follower_funcs`, `struct drm_panel_follower`, and `struct drm_panel`. The panel object stores parent device, backlight, connector type, registry list node, follower list and lock, prepared/enabled state, container pointer, and `kref`. APIs include `devm_drm_panel_alloc()`, `drm_panel_init()`, `drm_panel_get()`, `drm_panel_put()`, `drm_panel_add()`, `drm_panel_remove()`, prepare/unprepare, enable/disable, mode retrieval, OF lookup/orientation helpers, follower registration, and `drm_panel_of_backlight()`.

## Control Flow
A panel driver allocates or embeds a `drm_panel`, initializes it with callbacks, registers it, and exposes modes through mandatory `get_modes`. Display drivers find the panel, call prepare before video transmission, enable after scanout is active, disable before stopping video, and unprepare for power-down. Followers receive pre/post lifecycle notifications around panel power and visibility transitions.

## Dependencies
The header depends on Linux error, list, mutex, and kref support plus display-related forward declarations. Optional helpers are compiled behind `CONFIG_OF`, `CONFIG_DRM_PANEL`, and backlight class configuration.

## Integration Points
Panels integrate with connectors through connector type and `get_modes`, with DT through `of_drm_find_panel()`, with backlight providers through `drm_panel_of_backlight()`, and with dependent devices through follower callbacks.

## Risks
Lifecycle ordering is important: enabling backlight before video is ready or stopping scanout before disabling can produce visible glitches. Reference counting and follower removal must match registration. Optional stub behavior can hide missing panel support by returning `-ENODEV` or no-op success depending on the helper.

## Test/Build Signals
Builds should cover panel enabled/disabled configs, OF disabled builds, and backlight module/builtin combinations. Runtime validation should check prepare/enable ordering, follower notification order, mode reporting, and refcount cleanup on device removal.
