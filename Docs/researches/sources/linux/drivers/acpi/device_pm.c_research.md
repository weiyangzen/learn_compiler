# Research: sources/linux/drivers/acpi/device_pm.c

## Purpose
Implements generic ACPI device power-management policy for runtime PM, system sleep, wakeup enablement, ACPI power-state transitions, and the shared ACPI PM domain used by many non-PCI devices.

## Important APIs/Data Structures
- Core state helpers: `acpi_device_get_power()`, `acpi_device_set_power()`, `acpi_bus_init_power()`, `acpi_device_update_power()`, `acpi_device_fix_up_power*()`.
- Wake helpers: `acpi_pm_wakeup_event()`, `acpi_pm_set_device_wakeup()`, `acpi_dev_power_state_for_wake()`, `acpi_bus_can_wakeup()`, `acpi_pm_device_can_wakeup()`.
- PM notifier plumbing: `acpi_add_pm_notifier()`, `acpi_remove_pm_notifier()`, `acpi_pm_notify_handler()`.
- Device-state selection: `acpi_dev_pm_get_state()` and exported `acpi_pm_device_sleep_state()`.
- Generic suspend/resume wrappers: `acpi_dev_suspend()`, `acpi_dev_resume()`, runtime/system PM callbacks such as `acpi_subsys_runtime_suspend()`, `acpi_subsys_suspend_late()`, `acpi_subsys_resume()`, `acpi_subsys_poweroff_late()`, etc.
- PM-domain integration: `acpi_general_pm_domain`, `acpi_dev_pm_attach()`, `acpi_dev_pm_detach()`.

## Control Flow
Power-state initialization starts with `acpi_bus_init_power()`, which determines the current state from power resources and `_PSC`, references resources if needed, possibly evaluates `_PS0`, and stores the discovered state. Later callers can refresh it with `acpi_device_update_power()`.

Requested transitions flow through `acpi_device_set_power()`. It validates the target state, respects parent-state constraints, evaluates `_PSx` methods in ACPI-specified order relative to power-resource changes, handles the D3cold special case by using `_PS3` plus resource drop, and updates the cached state only on success. `acpi_device_get_power()` does the inverse, inferring state from resources and `_PSC`.

Suspend/resume behavior layers generic PM callbacks with ACPI operations. `acpi_dev_suspend()` optionally enables ACPI wakeup, computes the deepest allowed D-state for the target system state, and powers the device down. `acpi_dev_resume()` returns the device to D0 and disables wakeup. Runtime PM wrappers call these around `pm_generic_runtime_suspend/resume`, while the system-sleep callbacks decide whether runtime-suspended devices must be resumed first, whether ACPI resume can be postponed to normal resume, and how to handle noirq/freeze/poweroff stages.

Wakeup configuration is managed through `__acpi_device_wakeup_enable()` and `acpi_device_wakeup_disable()`, which synchronize GPE enable/disable and wake-power transitions under `acpi_wakeup_lock`. Separate PM notifier support lets ACPI system notifications generate wakeup-source events and optional device-specific resume work.

## Dependencies
- ACPI power-resource and wakeup infrastructure, including `_PSC`, `_PSx`, `_SxD`, `_SxW`, `_S0W`, GPE helpers, and wake-power helpers.
- Linux PM core: runtime PM, generic PM callbacks, PM domains, PM QoS, wake IRQ handling, wakeup sources, and system-sleep state selection.
- ACPI device/bus helpers from the rest of the ACPI core.
- `fan.h` for the special-case PM exclusion list used by `acpi_dev_pm_attach()`.

## Integration Points
- Exports the generic ACPI PM API used by many ACPI-aware drivers and helper layers.
- Installs the `acpi_general_pm_domain` on eligible devices through `acpi_dev_pm_attach()`, making ACPI the mid-layer PM implementation for those devices.
- Consumes wake notifications from firmware and turns them into PM wakeup-source events and resume requests.
- Consults PM QoS and wake-IRQ configuration so PM policy reflects both firmware and OS constraints.

## Risks
- Power transitions combine ACPI methods, shared power resources, parent/child constraints, and PM-core state, so ordering bugs can easily break probe, runtime PM, or resume paths.
- Wakeup enable counts and notifier-install state are lock-sensitive; mismatched enable/disable or notifier teardown could leave GPEs armed or leak wakeup sources.
- Device-state selection from `_SxD`/`_SxW`/`_S0W` assumes firmware correctness; bogus return values can either waste power or break wake capability.
- The PM domain is attached only to the first physical node of a shared ACPI companion, so consumers must preserve that invariant or risk duplicate power management.

## Test/Build Signals
- Built with ACPI PM support; most behavior is exercised indirectly by device probe/runtime PM/system sleep.
- Functional signals include correct `power_state`/`real_power_state` sysfs exposure, successful suspend/resume, working remote wakeup, and sane D-state choices under PM QoS constraints.
- Debug output reports power-state changes, invalid transitions, and wakeup handling. Failures typically surface as `-ENODEV`, `-EAGAIN`, or missing wake/resume behavior in consuming drivers.
