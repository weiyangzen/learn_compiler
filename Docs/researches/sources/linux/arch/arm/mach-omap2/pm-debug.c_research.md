# Research: sources/linux/arch/arm/mach-omap2/pm-debug.c

## Purpose
Implements debugfs-based instrumentation for OMAP powerdomain and clockdomain PM behavior, including state counters, per-state timers, and writable suspend/off-mode controls.

## Important APIs/Data Structures
- `pm_dbg_update_time()` is the key runtime hook used by the powerdomain framework to update residency timers.
- `pwrdm_state_names` maps power-state indices to strings.
- Debugfs show helpers: `pm_dbg_counters_show()` and `pm_dbg_timers_show()`.
- Writable debugfs attributes use `pwrdm_suspend_get/set()` and `option_get/set()`.

## Control Flow
- `pm_dbg_init()` creates `/sys/kernel/debug/pm_debug`, installs files for counters, timers, and `enable_off_mode`, then iterates over powerdomains via `pwrdm_for_each()` to create per-domain `suspend` knobs.
- `pm_dbg_update_time()` is called from the powerdomain core whenever state bookkeeping changes, accumulating time spent in prior states.
- Counter/timer readers walk all powerdomains and clockdomains to print snapshot data.

## Dependencies
- Depends on `debugfs`, `seq_file`, `sched_clock()`, and the mach-omap2 powerdomain/clockdomain frameworks.
- Uses OMAP3-specific suspend-state getters/setters through `pm.h`.

## Integration Points
- Closely coupled to `powerdomain.c`, which calls `pm_dbg_update_time()`.
- Provides operators and developers a live view into PM state transitions and a manual way to influence suspend targets on OMAP3.

## Risks
- Debug-only code still mutates live PM policy via debugfs, so misuse can force unsupported states.
- The file filters some domains like `emu`, `wkup`, and `dpll*`; that improves readability but can hide issues in those domains.

## Test/Build Signals
- Build signal depends on `CONFIG_PM_DEBUG` and `CONFIG_DEBUG_FS`.
- Runtime signal is successful creation of debugfs nodes and sensible counter/timer output during suspend and idle testing.
