# Research: sources/linux/drivers/gpu/drm/drm_client_sysrq.c

## Purpose

This file wires DRM internal clients into Magic SysRq so the framebuffer console can be force-restored with the `v` sysrq key. It is only active when `CONFIG_MAGIC_SYSRQ` is enabled.

## Important APIs/Data Structures

- `drm_client_sysrq_register()` adds a DRM device to the global sysrq restore list.
- `drm_client_sysrq_unregister()` removes a DRM device from that list and unregisters the key when the list becomes empty.
- `drm_client_sysrq_dev_list` stores devices through each device's `client_sysrq_list` node.
- `drm_client_sysrq_dev_lock` serializes registration, unregistration, and restore-list iteration.
- `drm_client_sysrq_restore_work` defers actual restore work out of sysrq handler context.

## Control Flow

- The first registered device installs sysrq key `v` with `register_sysrq_key()`.
- The sysrq handler schedules `drm_client_sysrq_restore_work` and returns quickly.
- The work function locks the global list, skips devices whose `switch_power_state` is `DRM_SWITCH_POWER_OFF`, and calls `drm_client_dev_restore(dev, true)` for the remaining devices.
- Unregister removes the device list node, warns if the node is unexpectedly empty, and unregisters key `v` when no DRM devices remain.

## Dependencies

- Kernel Magic SysRq support from `<linux/sysrq.h>`.
- DRM client event restore dispatch from `drm_client_dev_restore()`.
- DRM device state, especially `client_sysrq_list` and `switch_power_state`.

## Integration Points

- DRM devices register and unregister around their client/sysrq lifecycle so emergency restore can find active devices.
- Restore is delegated to the same client restore callbacks used elsewhere, but forced with the `force` argument set to true.
- Workqueue scheduling keeps sysrq handler context small and avoids doing DRM locking directly from the key handler.

## Risks

- The file is compiled out when `CONFIG_MAGIC_SYSRQ` is disabled, so callers must rely on declarations or stubs elsewhere.
- Restore iteration holds `drm_client_sysrq_dev_lock` while calling `drm_client_dev_restore()`, which may take other DRM locks; lock ordering must remain compatible.
- A device whose `client_sysrq_list` was not initialized or was removed twice can trigger the unregister warning path.

## Test/Build Signals

- Build signal is conditional on `CONFIG_MAGIC_SYSRQ`; with it enabled, the file should register sysrq key `v` on first DRM device registration.
- Runtime signal is the sysrq action message "Restore framebuffer console" and successful forced client restore work.
- Teardown testing should verify key unregistration after the last device and no restore attempt for `DRM_SWITCH_POWER_OFF` devices.
