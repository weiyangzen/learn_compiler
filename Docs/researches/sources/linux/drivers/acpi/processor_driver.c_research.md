# Research: sources/linux/drivers/acpi/processor_driver.c

## Purpose
This file is the top-level ACPI processor driver. It binds ACPI processor objects onto `cpu_subsys`, starts and stops per-CPU processor services, handles ACPI notifications, and wires processor hotplug and cpufreq/cpuidle coordination together.

## Important APIs/Data Structures
- `processor_device_ids[]` matches `ACPI_PROCESSOR_OBJECT_HID` and `ACPI_PROCESSOR_DEVICE_HID`.
- `acpi_processor_notify()` handles ACPI notification events for performance, power, throttling, and highest-performance changes.
- `__acpi_processor_start()` performs per-CPU initialization.
- `acpi_processor_stop()` tears down power, CPPC, and thermal state.
- CPU hotplug callbacks are `acpi_soft_cpu_online()` and `acpi_soft_cpu_dead()`.
- `acpi_processor_notifier()` is a cpufreq policy notifier that connects policy creation/removal to ACPI PPC and thermal QoS setup.

## Control Flow
- Module init exits early when `acpi_disabled` is set, otherwise it registers the cpufreq notifier, the ACPI idle driver, the driver object, and CPU hotplug states.
- When a processor device starts, the sequence is CPPC probe, idle/power initialization, optional PSS/perflib setup, thermal cooling registration, then ACPI notify handler install.
- ACPI notifications either refresh platform limits, refresh idle/throttling state, or push cpufreq limit updates, then emit a netlink event.
- On CPU online, first-time CPUs run the full start path; previously online CPUs only refresh PPC, hotplug power state, and throttling coordination.
- Module exit unregisters notifiers, hotplug states, the driver, and the idle driver in reverse order.

## Dependencies
- Depends on `processor_idle.c`, `processor_perflib.c`, `processor_thermal.c`, `processor_throttling.c`, and CPPC helpers exposed through `acpi/processor.h` and local `internal.h`.
- Uses kernel CPU hotplug, cpufreq, cpuidle, and ACPI device core infrastructure.

## Integration Points
- Bridges ACPI notifications into cpufreq via `cpufreq_update_limits()`.
- Registers CPU cooling devices through the thermal submodule during processor start.
- Ensures the idle driver is globally registered before per-CPU power init can succeed.
- The weak `acpi_processor_init_invariance_cppc()` hook lets architecture-specific code defer frequency invariance setup until all CPUs have been probed.

## Risks
- Ordering matters: if notify handlers or cpufreq notifiers come up before subordinate subsystems are initialized, stale or missing constraints are possible.
- A failed `__acpi_processor_start()` after partial setup relies on error unwinding through power and thermal exit only; future additions must keep that unwind path complete.
- Online/offline handling assumes `per_cpu(processors, cpu)` and the ACPI companion remain consistent through hotplug transitions.

## Test/Build Signals
- `CONFIG_ACPI_CPU_FREQ_PSS` changes whether PSS/throttling initialization is active.
- The file is the module entry point via `module_init()` and `module_exit()`, so load/unload testing exercises its lifecycle.
- Presence of `CPUHP_AP_ONLINE_DYN` and `CPUHP_ACPI_CPUDRV_DEAD` hooks signals explicit hotplug coverage requirements.
