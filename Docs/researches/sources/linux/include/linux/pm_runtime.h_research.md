# Research: sources/linux/include/linux/pm_runtime.h

## Purpose
Provides the public runtime power-management helper API for device drivers, including usage counting, autosuspend, supplier links, IRQ-safe operation, and PM callback macros.

## Important APIs/data structures
Important flags are `RPM_ASYNC`, `RPM_NOWAIT`, `RPM_GET_PUT`, `RPM_AUTO`, and `RPM_TRANSPARENT`. APIs include `__pm_runtime_idle/suspend/resume()`, `pm_runtime_get/put*()` variants, `pm_runtime_enable/disable()`, barriers, autosuspend configuration, supplier helpers, `pm_runtime_force_suspend/resume()`, `devm_pm_runtime_enable()`, and `DEFINE_RUNTIME_DEV_PM_OPS()`.

## Control flow
Drivers increment usage before accessing hardware, resume synchronously or asynchronously as needed, decrement usage, and optionally schedule autosuspend. System suspend can force runtime suspend/resume through the provided dev_pm_ops macros.

## Dependencies
The header depends on device core power fields, PM core callback declarations, workqueues, notifiers, and jiffies.

## Integration points
It links driver probe/remove, runtime callbacks, device links and suppliers, system sleep callbacks, autosuspend timers, and PM workqueue execution.

## Risks
Many inline helpers directly inspect `dev->power` fields and require the runtime PM lock or stable state. Disabled `CONFIG_PM` paths often compile to no-ops or simple status changes, so drivers must avoid depending on side effects that disappear.

## Test/build signals
Build with and without `CONFIG_PM`; driver tests should cover get/put balance, autosuspend expiration, forced system sleep, disable-with-resume, supplier links, and IRQ-safe paths.
