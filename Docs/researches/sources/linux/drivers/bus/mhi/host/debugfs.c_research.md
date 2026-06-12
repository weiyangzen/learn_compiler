# Research: sources/linux/drivers/bus/mhi/host/debugfs.c

## Purpose
Exposes MHI host runtime state through debugfs: PM/device/EE state, event and channel ring contexts, device inventory, register dumps, device-wake voting, and tunable controller timeout.

## Important APIs/data structures
- Show/open handlers:
  - `mhi_debugfs_states_show()`
  - `mhi_debugfs_events_show()`
  - `mhi_debugfs_channels_show()`
  - `mhi_debugfs_devices_show()`
  - `mhi_debugfs_regdump_show()`
  - `mhi_debugfs_device_wake_show()`
  - `mhi_debugfs_timeout_ms_show()`
- Writable controls:
  - `mhi_debugfs_device_wake_write()`
  - `mhi_debugfs_timeout_ms_write()`
- Lifecycle helpers:
  - `mhi_create_debugfs()`
  - `mhi_destroy_debugfs()`
  - `mhi_debugfs_init()`
  - `mhi_debugfs_exit()`
- File-operation tables for each debugfs node.

## Control flow
- Global init creates a root debugfs directory named after `mhi_bus_type`.
- Per-controller creation makes a subdirectory and installs files:
  - `states`
  - `events`
  - `channels`
  - `devices`
  - `regdump`
  - `device_wake`
  - `timeout_ms`
- Most show handlers first ensure the device/controller is active enough for meaningful output.
- `states` reports PM/device/MHI/EE state and counters.
- `events` and `channels` walk the cached host context arrays and local ring pointers.
- `devices` lists the controller and all child `mhi_device` instances.
- `regdump` reads selected MHI/BHI/BHIE registers when register access is valid.
- `device_wake_write()` accepts `get` or `put` and routes to `mhi_device_get_sync()` / `mhi_device_put()`.
- `timeout_ms_write()` lets operators tune controller timeout behavior at runtime.

## Dependencies
- Debugfs and seq_file APIs.
- Public MHI types plus host internal helpers/macros from `internal.h`.
- Device traversal through the Linux driver model.

## Integration points
- Compiled only when `CONFIG_MHI_BUS_DEBUG` is enabled through the host Makefile/Kconfig pair.
- Interacts with the host PM and device-wake logic by exposing or modifying `timeout_ms` and wake votes.

## Risks
- Debugfs is intentionally powerful; `device_wake` and `timeout_ms` mutate runtime behavior.
- Register dump output depends on PM-state validity and can be misleading if operators ignore inactive-state checks.
- The file is diagnostic, so stale or partially synchronized state can still confuse debugging if other host code is mid-transition.

## Test/build signals
- Build inclusion is gated by `CONFIG_MHI_BUS_DEBUG`.
- Runtime validation is the presence of the expected debugfs tree and meaningful output for active controllers.
- Writable nodes provide immediate manual test hooks for wake voting and timeout updates.
