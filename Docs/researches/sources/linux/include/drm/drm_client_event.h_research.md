# Research: sources/linux/include/drm/drm_client_event.h

## Purpose
This header declares device-level event fanout helpers for DRM in-kernel clients and provides no-op inline stubs when `CONFIG_DRM_CLIENT` is disabled. It lets DRM core code call client event hooks without conditional logic at each call site.

## Important APIs/data structures
- With `CONFIG_DRM_CLIENT`, it declares `drm_client_dev_unregister()`, `drm_client_dev_hotplug()`, `drm_client_dev_restore()`, `drm_client_dev_suspend()`, and `drm_client_dev_resume()`.
- Without `CONFIG_DRM_CLIENT`, matching static inline functions do nothing.
- The only referenced data structure is `struct drm_device`.

## Control flow
DRM core or helper code calls these functions during device unregister, hotplug, lastclose restore, suspend, and resume. When clients are enabled, implementations iterate registered clients and invoke their callbacks. When disabled, the calls compile away to no-ops.

## Dependencies
The header includes `linux/types.h` and forward declares `drm_device`. It depends on the Kconfig symbol `CONFIG_DRM_CLIENT` to select real declarations versus stubs.

## Integration points
This bridges DRM device lifecycle events to the client abstraction in `drm_client.h`. It is used by core paths that must notify fbdev or other internal clients while remaining buildable without client support.

## Risks
When client support is disabled, callers must tolerate events having no effect. With client support enabled, event ordering matters: unregister should stop later hotplug/restore callbacks, and suspend state should defer or record hotplug work correctly.

## Test/build signals
Build signals include successful compilation with `CONFIG_DRM_CLIENT=y` and disabled. Runtime signals include client unregister, hotplug, restore, suspend, and resume callback delivery in fbdev/client configurations.
