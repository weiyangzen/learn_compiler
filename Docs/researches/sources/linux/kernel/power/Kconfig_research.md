# Research: sources/linux/kernel/power/Kconfig

## Purpose
`kernel/power/Kconfig` defines the configuration surface for system suspend, hibernation, autosleep, wake locks, PM debugging, power domains, CPU PM, and the Energy Model framework.

## Important APIs/Data Structures
- Sleep options: `SUSPEND`, `SUSPEND_FREEZER`, `SUSPEND_SKIP_SYNC`, `HIBERNATION`, `HIBERNATION_SNAPSHOT_DEV`, compressor choices, `PM_STD_PARTITION`, `PM_SLEEP`, `PM_SLEEP_SMP`, and `PM_SLEEP_SMP_NONZERO_CPU`.
- Opportunistic sleep options: `PM_AUTOSLEEP` and `PM_USERSPACE_AUTOSLEEP`.
- Wake/power QoS options: `PM_WAKELOCKS`, `PM_WAKELOCKS_LIMIT`, `PM_WAKELOCKS_GC`, and `PM_QOS_CPU_SYSTEM_WAKEUP`.
- Core PM and debug options: `PM`, `PM_DEBUG`, `PM_ADVANCED_DEBUG`, `PM_TEST_SUSPEND`, `PM_SLEEP_DEBUG`, `DPM_WATCHDOG`, watchdog timeouts, `PM_TRACE`, and `PM_TRACE_RTC`.
- Platform/framework options: `APM_EMULATION`, `PM_CLK`, `PM_GENERIC_DOMAINS`, `WQ_POWER_EFFICIENT_DEFAULT`, `PM_GENERIC_DOMAINS_SLEEP`, `PM_GENERIC_DOMAINS_OF`, `CPU_PM`, and `ENERGY_MODEL`.

## Control Flow
Kconfig dependency and select relationships decide which power-management code is compiled. `PM_SLEEP` is enabled when suspend or hibernation callbacks are available and selects `PM`. SMP sleep support selects CPU hotplug. Hibernation selects crypto/compression dependencies and exposes a compressor choice. Debug features depend on core PM or PM sleep debug. `ENERGY_MODEL` is available when CPUFreq or devfreq support can supply DVFS data.

## Dependencies
- Architecture symbols such as `ARCH_SUSPEND_POSSIBLE`, `ARCH_HIBERNATION_POSSIBLE`, `ARCH_SUSPEND_NONZERO_CPU`, and `SYS_SUPPORTS_APM_EMULATION`.
- Subsystems such as swap, crypto, RTC, pstore, x86 RTC tracing, CPU idle, CPUFreq, devfreq, OF, clocks, and generic PM domains.
- User-facing sysfs paths and kernel parameters described in help text depend on corresponding source files in `kernel/power`.

## Integration Points
- `Makefile` entries in the same directory compile source files based on these symbols.
- `/sys/power/state`, hibernation resume arguments, autosleep, wake locks, PM watchdog, and energy model behavior are controlled by these options.
- Scheduler, thermal, CPUFreq/devfreq, and PM domain code can use the Energy Model when enabled.

## Risks
- Some options are explicitly discouraged except for specialized systems, especially disabling suspend freezer or enabling userspace autosleep.
- Hibernation help warns that mounting filesystems from a suspended image can corrupt data.
- Debug tracing through RTC can disturb the real-time clock after resume.
- `SUSPEND_SKIP_SYNC` changes only the default for runtime behavior and has a minor typo in the help text (`run-tim`).

## Test/Build Signals
- Kconfig tests should verify dependency resolution for suspend-only, hibernation-only, PM-debug, and Energy Model configurations.
- Build signals come from matching `Makefile` object inclusion to selected symbols.
- Runtime validation includes suspend/hibernate sysfs availability, watchdog behavior under PM debug, and energy-model registration when `CONFIG_ENERGY_MODEL=y`.
