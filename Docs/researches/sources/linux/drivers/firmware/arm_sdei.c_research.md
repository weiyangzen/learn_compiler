# Research: sources/linux/drivers/firmware/arm_sdei.c

## Purpose
This file implements the ARM Software Delegated Exception Interface driver. It discovers the firmware conduit, resets and masks the SDEI interface, registers/unregisters SDEI events, handles CPU-local registration for private events, integrates with CPU hotplug, suspend/hibernate/reboot, and provides GHES helpers for ACPI error notification events.

## Important APIs/Data Structures
- `sdei_event_register()`, `sdei_event_enable()`, `sdei_event_disable()`, and `sdei_event_unregister()` manage firmware event lifecycle.
- `sdei_mask_local_cpu()` and `sdei_unmask_local_cpu()` mask or unmask SDEI delivery on the current CPU.
- `sdei_api_event_context()` exposes the firmware event context query and is marked `NOKPROBE_SYMBOL`.
- `sdei_register_ghes()` and `sdei_unregister_ghes()` bind ACPI GHES notifications to SDEI events.
- `sdei_event_handler()` dispatches firmware-entered events to registered callbacks.
- `sdei_handler_abort()` attempts to complete an in-progress normal or critical SDEI handler during crash handling.
- `struct sdei_event` stores event number, type, priority, reregister/reenable policy, and either one shared registration object or a per-CPU private registration object.
- `struct sdei_crosscall_args` collects errors from cross-CPU registration, enable, disable, and unregister operations.

## Control Flow
Initialization registers a platform driver at `arch_initcall()`. Device-tree systems probe through compatible `arm,sdei-1.0`; ACPI systems call `acpi_sdei_init()` to register a simple platform device if an SDEI ACPI table exists. `sdei_probe()` chooses SMC or HVC through `sdei_get_conduit()`, reads the firmware version, rejects non-major-version-1 firmware, resets private and shared state, obtains the architecture entry point, registers CPU PM and reboot notifiers, and installs a CPU hotplug state.

Every firmware call passes through `invoke_sdei_fn()`, which calls the selected SMCCC conduit and translates SDEI status values to Linux errno values. If probing failed or the interface is marked broken, it returns `-EIO` and suppresses normal firmware-facing work.

Event registration is serialized by `sdei_events_lock`, with `sdei_list_lock` protecting the event list. `sdei_event_create()` queries event priority/type and allocates either a shared `struct sdei_registered_event` or one per possible CPU. Shared events are registered once with `SDEI_EVENT_REGISTER_RM_ANY`. Private events are registered on each CPU using `on_each_cpu()` and per-CPU registration storage. Enable/disable follows the same shared-versus-private split. Successful register/enable calls set `reregister` and `reenable`, which drive hotplug and hibernate restoration.

CPU hotplug down unregisters private events and masks the local CPU; hotplug up re-registers and re-enables private events then unmasks. Suspend masks/unmasks all CPUs. Hibernate freeze removes the hotplug state and unregisters shared events without destroying software state; thaw re-registers shared events and reinstalls hotplug; restore resets the platform first. Reboot removes hotplug and resets firmware.

## Dependencies
The file depends on ARM SMCCC calls, architecture SDEI entry helpers, ACPI and OF probing, CPU hotplug, CPU PM notifiers, reboot notifiers, SMP cross-calls, per-CPU storage, mutex/spinlock serialization, GHES structures, and SDEI constants from `linux/arm_sdei.h`.

## Integration Points
The firmware-facing integration is SMCCC SMC/HVC. The arch layer supplies `sdei_arch_get_entry_point()` and per-CPU active event state used by abort handling. ACPI GHES integrates through `sdei_register_ghes()` using `ghes->generic->notify.vector`. Power management integrates through `dev_pm_ops`, `cpu_pm_register_notifier()`, and `cpuhp_setup_state()`. Device discovery integrates with both OF and ACPI.

## Risks
SDEI event callbacks can run in sensitive contexts, so callbacks and lifecycle code must not assume ordinary sleepable context except where the API explicitly warns with `WARN_ON(in_nmi())` or `might_sleep()`. The event list is walked under spinlock in several paths while firmware calls are made, so future changes must respect the existing lock ordering and context expectations. `sdei_mark_interface_broken()` globally disables firmware calls and masks all CPUs; partial probe failures can leave clients seeing `-EIO`. Private event recovery relies on hotplug callbacks honoring `reregister` and `reenable`. GHES unregister retries only a small number of times on `-EINPROGRESS`.

## Test/Build Signals
Build coverage is driven by the `sdei` platform driver and ACPI initialization path. Runtime signals include probe logging an SDEI v1 firmware version, successful platform reset, installed CPU PM/reboot/hotplug notifiers, GHES registration success, no warnings from mask/unmask on idle transitions, and correct recovery across CPU hotplug, suspend/resume, hibernate freeze/thaw/restore, reboot, and crash abort paths.
