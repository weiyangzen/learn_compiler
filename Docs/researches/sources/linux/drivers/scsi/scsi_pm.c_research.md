# Research: sources/linux/drivers/scsi/scsi_pm.c

## Purpose

`scsi_pm.c` implements SCSI bus power-management glue. It coordinates system sleep callbacks, runtime PM callbacks, block queue PM state, and helper APIs that take and release runtime PM references on SCSI devices, targets, and hosts.

## Important APIs/data structures

- System sleep helpers: `scsi_bus_prepare()`, `scsi_bus_suspend()`, `scsi_bus_resume()`, `scsi_bus_freeze()`, `scsi_bus_thaw()`, `scsi_bus_poweroff()`, and `scsi_bus_restore()`.
- Runtime callbacks: `scsi_runtime_suspend()`, `scsi_runtime_resume()`, and `scsi_runtime_idle()`.
- Device helpers: `scsi_autopm_get_device()` and `scsi_autopm_put_device()`, exported GPL-only.
- Internal target/host helpers: `scsi_autopm_get_target()`, `scsi_autopm_put_target()`, `scsi_autopm_get_host()`, and `scsi_autopm_put_host()`.
- Driver PM dispatch uses `const struct dev_pm_ops *pm` from `dev->driver->pm`.

## Control flow

For system sleep, SCSI devices are quiesced before the driver-specific callback is invoked. If the callback fails, the device is resumed to undo quiescing. Resume-style callbacks invoke the driver callback first, then always call `scsi_device_resume()`. Host devices run `scsi_complete_async_scans()` in prepare so suspend does not race with asynchronous discovery.

For runtime PM, SCSI device suspend calls `blk_pre_runtime_suspend()`, optional driver `runtime_suspend`, and `blk_post_runtime_suspend()`. Runtime resume wraps the driver callback between block-layer pre/post resume calls. Runtime idle schedules autosuspend for SCSI devices and returns `-EBUSY` to keep the PM core from immediately suspending through the idle callback.

## Dependencies

The file depends on Linux PM runtime, block PM helpers, and SCSI device/driver/host abstractions. It includes `scsi_priv.h` for declarations such as `scsi_complete_async_scans()` and SCSI type checks.

## Integration points

`scsi_priv.h` exposes `scsi_bus_pm_ops` and the autopm target/host helpers under `CONFIG_PM`. `scsi_sysfs.c` installs `scsi_bus_pm_ops` in `scsi_bus_type`. `scsi_scan.c` uses autopm helpers around scanning and manual device addition to keep hosts and targets active while probing.

## Risks

PM ordering is sensitive: scans must finish before host suspend, queues must be quiesced before driver sleep callbacks, and block PM state must track runtime suspend results. `pm_runtime_get_sync()` can return `-EACCES`; the helpers intentionally treat that as non-fatal, while other failures are balanced with a put. Resume paths always call `scsi_device_resume()`, so driver errors do not leave the SCSI queue quiesced.

## Test/build signals

Build should cover `CONFIG_PM_SLEEP`, `CONFIG_PM`, and configurations where sleep PM is compiled out. Useful runtime signals include device debug logs for suspend/resume/runtime transitions, no async scan activity during suspend prepare, and correct queue behavior across runtime autosuspend/resume.
