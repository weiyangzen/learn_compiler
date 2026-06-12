# Research: sources/linux/drivers/base/power/clock_ops.c

## Purpose
This file provides generic power-management helpers for clocks attached to devices. In full `CONFIG_PM_CLK` builds it maintains per-device PM clock lists and suspend/resume sequencing; in fallback builds it force-enables or force-disables clocks via bus notifications.

## Important APIs/Data Structures
- `struct pm_clock_entry`: per-clock list node with connection id, `struct clk *`, state, and whether enable/prepare are coupled.
- Locking helpers around `struct pm_subsys_data`:
  `pm_clk_list_lock()`, `pm_clk_list_unlock()`, `pm_clk_op_lock()`, `pm_clk_op_unlock()`.
- Clock-list lifecycle:
  `pm_clk_add()`, `pm_clk_add_clk()`, `of_pm_clk_add_clks()`, `pm_clk_remove_clk()`, `pm_clk_init()`, `pm_clk_create()`, `pm_clk_destroy()`, `devm_pm_clk_create()`.
- PM operations:
  `pm_clk_suspend()`, `pm_clk_resume()`, `pm_clk_runtime_suspend()`, `pm_clk_runtime_resume()`.
- Notifier entry point:
  `pm_clk_add_notifier()`.

## Control Flow
- In `CONFIG_PM_CLK` builds:
  `__pm_clk_add()` allocates a `pm_clock_entry`, optionally copies the connection id, acquires/prepares the clock with `pm_clk_acquire()`, and appends it to the device’s `clock_list`.
- `pm_clk_acquire()` distinguishes three states:
  plain acquired, prepared, or error; it also tracks clocks whose operations may sleep because prepare implies enable.
- `pm_clk_suspend()` walks the list in reverse and disables active clocks, using either `clk_disable()` or `clk_disable_unprepare()` depending on the stored state.
- `pm_clk_resume()` walks forward and re-enables clocks via `__pm_clk_enable()`.
- `pm_clk_destroy()` moves all entries to a temporary list under lock, drops the device’s PM subsys data, and then tears each entry down outside the lock.
- `pm_clk_runtime_suspend()` suspends the device generically first and only then suspends clocks; on clock failure it resumes the device back.
- `pm_clk_runtime_resume()` resumes clocks before calling the generic device runtime-resume helper.
- `pm_clk_notify()` in this mode reacts to `BUS_NOTIFY_ADD_DEVICE` and `BUS_NOTIFY_DEL_DEVICE`, creating PM clock state, assigning a PM domain, and adding/removing managed clocks.
- In `!CONFIG_PM_CLK` builds the notifier instead force-enables clocks on driver bind and force-disables them on unbind events.

## Dependencies
- Clock framework APIs: `clk_get/put`, `clk_prepare[_enable]`, `clk_disable[_unprepare]`, `clk_is_enabled_when_prepared()`.
- Device PM support from `power.h`, especially `dev_to_psd()`, `dev_pm_get_subsys_data()`, and the generic runtime PM callbacks.
- OF clock enumeration for `of_pm_clk_add_clks()`.
- Bus notifier infrastructure for `pm_clk_add_notifier()`.

## Integration Points
- Couples clock management to the generic `pm_subsys_data` object attached to each device.
- Lets bus or domain code install a notifier that automatically seeds PM clock management for matching devices.
- Acts as the clock-aware wrapper around runtime PM by sequencing generic device callbacks with clock gating.
- OF-described devices can bulk-register all parent clocks with `of_pm_clk_add_clks()`.

## Risks
- The mixed mutex/spinlock design is intentional because clock operations may or may not sleep; changes here are concurrency-sensitive.
- `clock_op_might_sleep` is a derived counter that must stay in sync with list membership for atomic-context safety.
- Runtime suspend intentionally suspends the device before clocks, and resume does the reverse; callers assuming a different order could break hardware.
- The notifier path sets `dev->pm_domain` from external data, so misuse can overwrite unrelated PM-domain assignments.

## Test/Build Signals
- Build behavior differs sharply between `CONFIG_PM_CLK=y` and `n`; both configurations matter.
- Useful runtime validation includes:
  adding/removing named clocks, OF bulk clock registration, system/runtime suspend-resume sequencing, and notifier-driven device add/delete flows.
- The strongest negative tests are atomic-context calls into `pm_clk_suspend()` / `pm_clk_resume()` when some clock ops may sleep, plus failures in `clk_prepare()` or `clk_enable()`.
