# Research: sources/linux/drivers/base/power/generic_ops.c

## Purpose
This file provides thin generic wrappers that let buses or subsystems delegate PM callbacks directly to a bound driver’s `dev_pm_ops` when they do not need custom policy.

## Important APIs/Data Structures
- Runtime PM wrappers:
  `pm_generic_runtime_suspend()`, `pm_generic_runtime_resume()`.
- System-sleep wrappers:
  `pm_generic_prepare()`, `pm_generic_suspend_noirq()`, `pm_generic_suspend_late()`, `pm_generic_suspend()`, `pm_generic_freeze_noirq()`, `pm_generic_freeze()`, `pm_generic_poweroff_noirq()`, `pm_generic_poweroff_late()`, `pm_generic_poweroff()`, `pm_generic_thaw_noirq()`, `pm_generic_thaw()`, `pm_generic_resume_noirq()`, `pm_generic_resume_early()`, `pm_generic_resume()`, `pm_generic_restore_noirq()`, `pm_generic_restore_early()`, `pm_generic_restore()`, `pm_generic_complete()`.
- `CALL_PM_OP(dev, op)` macro centralizes the “driver exists and callback exists” test.

## Control Flow
- Every wrapper checks whether `dev->driver` exists and whether the relevant callback pointer is non-NULL.
- If so, it invokes the driver callback and returns the callback’s value.
- If not, it returns success (`0`) for integer callbacks or does nothing for `pm_generic_complete()`.
- `pm_generic_prepare()` and `pm_generic_complete()` are written explicitly instead of using the macro because they touch `prepare` and `complete`, which have slightly different signatures and semantics in the code style here.

## Dependencies
- `struct device`, `struct device_driver`, and `struct dev_pm_ops`.
- PM config guards: runtime wrappers depend on `CONFIG_PM`; system-sleep wrappers depend on `CONFIG_PM_SLEEP`.
- Export infrastructure because most wrappers are shared across subsystems.

## Integration Points
- Platform bus PM ops in `platform.c` use `pm_generic_runtime_suspend()` and `pm_generic_runtime_resume()`.
- Other buses or generic subsystems can reuse these wrappers instead of duplicating “call into driver if present” code.
- The file forms the lowest-policy layer in driver-core PM callback dispatch.

## Risks
- These helpers intentionally add no ordering, locking, or policy of their own; callers must ensure the surrounding PM state machine is correct.
- Because absent callbacks are treated as success, missing PM coverage can be silent.
- Any change to the dispatch macro affects many exported wrappers at once.

## Test/Build Signals
- Validation is straightforward:
  bind a device with and without each relevant driver callback and confirm that the wrapper returns the callback result or `0`.
- Build coverage should include both `CONFIG_PM` and `CONFIG_PM_SLEEP` toggles, since large parts of the file compile conditionally.
