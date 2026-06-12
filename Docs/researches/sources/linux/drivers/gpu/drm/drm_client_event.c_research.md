# Research: sources/linux/drivers/gpu/drm/drm_client_event.c

## Purpose

This file dispatches DRM device events to registered in-kernel clients. It handles unregister, hotplug, restore, suspend, resume, and debugfs reporting for the DRM client list.

## Important APIs/Data Structures

- Exported event APIs are `drm_client_dev_unregister()`, `drm_client_dev_hotplug()`, `drm_client_dev_suspend()`, and `drm_client_dev_resume()`.
- `drm_client_dev_restore()` is an internal restore dispatcher used by sysrq and other DRM internals.
- `struct drm_client_dev` state fields used here include `list`, `name`, `funcs`, `suspended`, `hotplug_pending`, and `hotplug_failed`.
- `dev->clientlist` and `dev->clientlist_mutex` serialize client iteration.
- Under `CONFIG_DEBUG_FS`, `drm_client_debugfs_init()` adds an `internal_clients` debugfs file.

## Control Flow

- `drm_client_dev_unregister()` exits early for non-modeset devices, then removes each client from the device list and invokes the client's `unregister()` callback or falls back to `drm_client_release()`.
- `drm_client_dev_hotplug()` checks modeset support and connector count, then calls `drm_client_hotplug()` for each client under the client-list mutex.
- `drm_client_hotplug()` skips clients without callbacks, clients with prior hotplug failure, and suspended clients. Suspended clients record `hotplug_pending` for resume-time handling.
- `drm_client_dev_restore()` walks clients with restore callbacks and stops at the first callback that returns success, giving one client the privilege to restore display ownership.
- Suspend dispatch calls each non-suspended client's optional `suspend()` hook, logs the result, and marks it suspended. Resume dispatch calls optional `resume()`, clears suspended state, and replays a pending hotplug if needed.
- Debugfs listing prints the names of currently registered internal clients.

## Dependencies

- DRM client, device, driver, debugfs, and printer APIs.
- Client callbacks supplied through `struct drm_client_funcs`.
- `drm_core_check_feature(dev, DRIVER_MODESET)` gates client operations that only make sense for KMS devices.

## Integration Points

- `drm_dev_unregister()` uses the unregister helper during device teardown.
- `drm_kms_helper_hotplug_event()` calls the hotplug helper so fbdev and other internal clients can re-probe outputs.
- `drm_client_sysrq.c` uses `drm_client_dev_restore()` for emergency framebuffer console restoration.
- Debugfs consumers use `internal_clients` to inspect active kernel clients.

## Risks

- Hotplug failures are sticky through `client->hotplug_failed`, so a transient failure can suppress later hotplug processing for that client.
- Client callbacks run under `clientlist_mutex`; callbacks must avoid lock inversions with other DRM paths that may also touch the client list.
- Unregister callbacks are expected to consume and free the client. A callback that leaves dangling list or device references can corrupt teardown.
- Restore stops after the first successful client, so callback ordering affects which client regains display control.

## Test/Build Signals

- Build signal is successful export of hotplug, suspend, resume, and unregister helpers.
- Runtime signals include debugfs `internal_clients`, hotplug callback logs, and correct pending-hotplug replay after suspend/resume.
- Teardown tests should verify all clients are removed exactly once and fallback release works when no unregister callback is supplied.
