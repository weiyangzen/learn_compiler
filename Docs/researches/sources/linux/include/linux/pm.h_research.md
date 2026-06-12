# Research: sources/linux/include/linux/pm.h

## Purpose
Defines the central Linux power-management interfaces, callback structures, PM event constants, wakeup state, and suspend/hibernate coordination APIs.

## Important APIs and Data Structures
- Data structures: `struct pm_message`, `struct dev_pm_ops`, `struct pm_subsys_data`, `struct dev_pm_info`, `struct dev_pm_domain`.
- Enums: `enum rpm_status`, `enum rpm_request`, `enum dpm_order`.
- Macros/constants: `power_group_name`, `SYSTEM_SLEEP_PM_OPS`, `LATE_SYSTEM_SLEEP_PM_OPS`, `NOIRQ_SYSTEM_SLEEP_PM_OPS`, `RUNTIME_PM_OPS`, `SET_SYSTEM_SLEEP_PM_OPS`, `SET_SYSTEM_SLEEP_PM_OPS`, `SET_LATE_SYSTEM_SLEEP_PM_OPS`, `SET_LATE_SYSTEM_SLEEP_PM_OPS`, `SET_NOIRQ_SYSTEM_SLEEP_PM_OPS`, `SET_NOIRQ_SYSTEM_SLEEP_PM_OPS`, `SET_RUNTIME_PM_OPS`, `SET_RUNTIME_PM_OPS`, `_DEFINE_DEV_PM_OPS`. These are primarily constant/helper macro values used by callers and consumers.
- Functions/prototypes: `pm_vt_switch_required()`, `pm_vt_switch_unregister()`, `cxl_mem_active()`, `dev_pm_get_subsys_data()`, `dev_pm_put_subsys_data()`, `device_pm_lock()`, `dpm_resume_start()`, `dpm_resume_end()`, `dpm_resume_noirq()`, `dpm_resume_early()`, `dpm_resume()`, `dpm_complete()`, `device_pm_unlock()`, `dpm_suspend_end()`, `dpm_suspend_start()`, `dpm_suspend_noirq()`, plus more.
- Callback hooks carried in data structures include `pm_power_off()`, `prepare()`, `complete()`, `suspend()`, `resume()`, `freeze()`, `thaw()`, `poweroff()`, `restore()`, `suspend_late()`, `resume_early()`, `freeze_late()`, `thaw_early()`, `poweroff_late()`, plus more.
- `struct pm_message` notable fields include `event`, `pm_message_t`, `prepare() callback`, `complete() callback`, `suspend() callback`, `resume() callback`, `freeze() callback`, `thaw() callback`; these are the fields most likely to define the driver contract.
- `struct dev_pm_ops` notable fields include `prepare() callback`, `complete() callback`, `suspend() callback`, `resume() callback`, `freeze() callback`, `thaw() callback`, `poweroff() callback`, `restore() callback`; these are the fields most likely to define the driver contract.
- `struct pm_subsys_data` notable fields include `lock`, `refcount`, `clock_op_might_sleep`, `clock_mutex`, `clock_list`, `domain_data`; these are the fields most likely to define the driver contract.
- `struct dev_pm_info` notable fields include `power_state`, `driver_flags`, `lock`, `entry`, `completion`, `wakeup`, `work_in_progress`, `suspend_timer`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.
Conditional inline stubs are part of the build-time control flow: callers can compile when a feature is disabled, while enabled builds bind to the real implementation.

## Dependencies
The header directly includes `<linux/completion.h>`, `<linux/export.h>`, `<linux/hrtimer_types.h>`, `<linux/mutex.h>`, `<linux/spinlock.h>`, `<linux/types.h>`, `<linux/util_macros.h>`, `<linux/wait.h>` and additional local/kernel headers, so users inherit those type definitions and helper macros.
Kconfig symbols referenced in this file: `CONFIG_CXL_SUSPEND`, `CONFIG_PM`, `CONFIG_PM_CLK`, `CONFIG_PM_GENERIC_DOMAINS`, `CONFIG_PM_SLEEP`, `CONFIG_VT_CONSOLE_SLEEP`.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/pm.h` is included by legacy board files, platform-device setup code, or the matching power management driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- This public kernel header is meant for cross-subsystem include use, so changes affect every compilation unit that includes it, not just one driver directory.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Callback hooks must obey the driver context that invokes them; sleeping, locking, or lifetime assumptions can be wrong if board code treats them as generic utility calls.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.
- Inline disabled-feature stubs must preserve caller expectations for return values and side effects, or disabled Kconfig builds will behave differently from enabled builds.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
