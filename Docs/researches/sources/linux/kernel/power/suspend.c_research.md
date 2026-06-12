# Research: sources/linux/kernel/power/suspend.c

## Purpose
`suspend.c` implements system suspend states: suspend-to-idle, standby, and suspend-to-RAM. It manages state labels, platform operation registration, s2idle coordination, common suspend preparation, device/syscore suspend and resume sequencing, PM test levels, and the exported `pm_suspend()` entrypoint.

## Important APIs/Data Structures
- `pm_states[]` and `mem_sleep_states[]` back `/sys/power/state` and `/sys/power/mem_sleep`.
- `mem_sleep_current`, `mem_sleep_default`, `pm_suspend_target_state`, and `pm_suspend_global_flags` hold suspend policy and transition state.
- `suspend_set_ops()` installs `struct platform_suspend_ops`; `s2idle_set_ops()` installs `struct platform_s2idle_ops`.
- `s2idle_state`, `s2idle_wait_head`, and `s2idle_lock` coordinate suspend-to-idle entry and wakeup.
- `suspend_devices_and_enter()` suspends devices and enters the low-power state.
- `pm_suspend()` validates a requested state, runs `enter_state()`, and records suspend errno statistics.

## Control Flow
`pm_states_init()` makes `freeze` and `mem` visible initially, and `suspend_set_ops()` later exposes platform-supported `standby` and `deep` states. `mem_sleep_default=` can choose the preferred `mem_sleep_current`.

`pm_suspend()` calls `enter_state()`. This validates the state, takes `system_transition_mutex`, begins s2idle if needed, optionally syncs filesystems, clears suspend flags, prepares the console, runs PM notifiers, optionally freezes filesystems, freezes tasks, and honors PM test level `freezer`.

`suspend_devices_and_enter()` begins platform suspend, suspends consoles and devices, optionally stops at the devices test level, then loops through `suspend_enter()` while the platform asks to suspend again. `suspend_enter()` runs late/noirq device suspend, platform prepare hooks, s2idle loop or CPU/IRQ/syscore suspend, platform `enter()`, and then unwinds noirq, early, and normal resume phases. `suspend_finish()` thaws tasks/filesystems, sends post-suspend notifiers, and restores the console.

For suspend-to-idle, `s2idle_loop()` repeatedly checks wake conditions, calls optional platform check hooks, and uses `s2idle_enter()` to push all CPUs into idle until `s2idle_wake()` marks the state as wake.

## Dependencies
- Device PM core, syscore ops, CPU hotplug, cpuidle, console suspend, freezer, filesystem freeze, wakeup event core, and PM tracepoints.
- Platform operations from architecture/ACPI/SoC code.
- `main.c` provides sync policy, PM notifier helpers, PM statistics, and `pm_test_level`.

## Integration Points
- `/sys/power/state` and `/sys/power/mem_sleep` dispatch here through `main.c`.
- Platform drivers register suspend support with `suspend_set_ops()` and s2idle support with `s2idle_set_ops()`.
- Hibernation `power_down()` can use `suspend_devices_and_enter()` for hibernation mode `suspend`.
- `suspend_test.c` calls `pm_suspend()` for RTC wakealarm tests.

## Risks
- Ordering across platform hooks, device PM phases, syscore suspend, CPU offlining, and IRQ state is strict; each error path must resume the matching completed phase.
- Suspend-to-idle wakeup checks require `s2idle_lock` ordering to avoid losing wakeups.
- CXL memory can suppress deep sleep support.
- PM test levels intentionally stop mid-transition and must still unwind cleanly.
- `sync_on_suspend_enabled` can abort entry if a wakeup event occurs during filesystem sync.

## Test/Build Signals
- Build coverage should include `CONFIG_SUSPEND`, `CONFIG_PM_DEBUG`, and platforms with and without `suspend_ops`.
- Runtime logs include `suspend entry`, `Suspending system`, device suspend timing from `suspend_test_start/finish`, and `suspend exit`.
- PM debug test levels can exercise freezer, devices, platform, CPUs, and core phases.
- s2idle tests should verify wakeup through `s2idle_wake()` and no lost wakeups under concurrent wake events.
