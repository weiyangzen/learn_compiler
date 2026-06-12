# Research: sources/linux/drivers/usb/core/offload.c

## Purpose
`offload.c` tracks whether a USB device or its descendants have active transfer offload users. The state is intended for power-management decisions when another entity is handling USB transfers outside the normal host path.

## Important APIs/Data Structures
- `usb_offload_get()` increments `udev->offload_usage` if the device is active and PM changes are not locked.
- `usb_offload_put()` decrements `offload_usage` when nonzero under the same active/lock checks.
- `usb_offload_check()` recursively checks a device and children for active offload usage while device locks are held.
- `usb_offload_set_pm_locked()` toggles `udev->offload_pm_locked`.
- `udev->offload_lock`, `offload_usage`, and `offload_pm_locked` are the core state.

## Control Flow
`get` and `put` first take a device reference, require `pm_runtime_get_if_active()` to succeed, then lock `offload_lock`. If PM is locked, they return `-EAGAIN`; otherwise they adjust usage and drop the runtime-PM/device references. `usb_offload_check()` tests the current device first, then walks hub children, locking each child while recursing.

## Dependencies
- USB device lifetime helpers `usb_get_dev()` and `usb_put_dev()`.
- Runtime PM via `pm_runtime_get_if_active()` and `pm_runtime_put_autosuspend()`.
- Hub child iteration via `usb_hub_for_each_child()`.
- Internal USB declarations in `"usb.h"`.

## Integration Points
- Power-management code can set `offload_pm_locked` before transitions and call `usb_offload_check()` to decide whether offloaded activity blocks or changes a transition.
- Offload-capable drivers or platform components call `usb_offload_get()` and `usb_offload_put()` around their active offload sessions.

## Risks
- `usb_offload_check()` requires the caller to hold the current device lock and to lock out PM changes across the subtree; otherwise the recursive answer can race with new offload users.
- `get`/`put` fail with `-EBUSY` unless the device is already runtime-active.
- `put` silently ignores underflow by only decrementing when usage is nonzero, so mismatched callers may be hard to diagnose.

## Test/Build Signals
- Build requires usbcore fields added to `struct usb_device`.
- Validate runtime-PM races: offload get/put on active and inactive devices, PM lock transitions returning `-EAGAIN`, and recursive child activity under hubs.
