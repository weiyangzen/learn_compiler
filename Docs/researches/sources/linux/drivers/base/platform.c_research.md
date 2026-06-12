# Research: sources/linux/drivers/base/platform.c

## Purpose
This file implements the platform bus core: resource lookup helpers, platform-device allocation/registration, driver registration and matching, DMA setup, PM delegation, and uevent/modalias behavior for platform devices.

## Important APIs/Data Structures
- Global objects:
  `platform_bus`, `platform_bus_type`, and the auto-id allocator `platform_devid_ida`.
- Resource helpers:
  `platform_get_resource()`, `platform_get_mem_or_io()`, `platform_get_resource_byname()`, `platform_get_irq*()`, `platform_irq_count()`, `devm_platform_get_irqs_affinity()`, and I/O remap wrappers.
- Device lifecycle:
  `platform_device_alloc()`, `platform_device_add_resources()`, `platform_device_add_data()`, `platform_device_add()`, `platform_device_del()`, `platform_device_register()`, `platform_device_unregister()`, `platform_device_register_full()`, `platform_add_devices()`.
- Driver lifecycle:
  `__platform_driver_register()`, `platform_driver_unregister()`, `__platform_driver_probe()`, `__platform_create_bundle()`, `__platform_register_drivers()`, `platform_unregister_drivers()`.
- Matching/PM/DMA hooks:
  `platform_match()`, `platform_probe()`, `platform_remove()`, `platform_shutdown()`, `platform_dma_configure()`, `platform_dma_cleanup()`.

## Control Flow
- Bus init:
  `platform_bus_init()` registers the root `platform` device and then the `platform` bus type.
- Device registration:
  `platform_device_alloc()` allocates a combined object, initializes the embedded device, and applies default DMA masks.
  `platform_device_add()` sets the parent/bus, assigns a device name from the explicit or auto id, claims MEM/IO resources into global resource trees, and finally calls `device_add()`.
- Device teardown:
  `platform_device_del()` removes the device, frees any auto-assigned id, and releases claimed resources; `platform_device_put()` drops the object reference.
- Driver registration:
  `__platform_driver_register()` attaches the bus and owner, then uses generic driver-core registration.
  `__platform_driver_probe()` is the non-hotpluggable fast path: it forces synchronous probing, blocks deferred probing, registers the driver, then fails unless a device has already bound.
- Probe path:
  `platform_probe()` rejects one-shot probe stubs after they have been consumed, applies OF clock defaults, attaches the device to a PM domain with power-on/power-off flags, and then calls the driver’s `.probe`.
- Matching order:
  `platform_match()` checks `driver_override`, then OF match, ACPI match, static id table match, and finally plain device-name equality.
- IRQ lookup:
  `platform_get_irq_affinity()` tries firmware-native lookup first, then resource-table lookup, applies trigger flags from resources, optionally falls back to ACPI GPIO interrupts for index 0, and returns affinity metadata when requested.
- PM wrappers:
  `platform_pm_suspend/resume/freeze/thaw/poweroff/restore()` prefer `dev_pm_ops` callbacks and fall back to legacy `platform_driver` suspend/resume hooks.

## Dependencies
- Core driver model, resource tree management, firmware node support, OF, ACPI, IRQ, DMA/IOMMU, clock defaults, and PM-domain APIs.
- Generic PM helpers from `drivers/base/power`, especially `pm_generic_runtime_suspend()` and `pm_generic_runtime_resume()`.
- Config-sensitive code paths for `CONFIG_HAS_IOMEM`, `CONFIG_SUSPEND`, and `CONFIG_HIBERNATE_CALLBACKS`.

## Integration Points
- Almost every platform driver in the kernel depends on this file, either directly through registration helpers or indirectly through the bus type.
- Firmware integration is central:
  OF matching, ACPI matching, OF clock defaults, OF/ACPI DMA configuration, and uevent/modalias generation all converge here.
- PM-domain attachment occurs in the bus probe path, making platform devices first-class participants in generic power-domain management.
- IOMMU default-domain handling depends on the platform driver’s `driver_managed_dma` policy.

## Risks
- `platform_device_add()` claims resources before `device_add()`; failures must unwind correctly or MEM/IO reservations leak.
- `__platform_driver_probe()` explicitly forbids deferred probing, so drivers using it can fail in environments where dependencies appear later.
- Matching precedence can surprise drivers if OF or ACPI matches succeed before the legacy id table or name fallback.
- `platform_probe()` attaches PM domains but does not detach them here; teardown expectations rely on broader device/driver-core lifecycle.
- Auto-assigned ids are persistent state in a global ida and must be freed on all failure paths.

## Test/Build Signals
- Runtime signals are broad:
  successful device creation, resource reservation, IRQ retrieval, DMA configuration, PM-domain attachment, and driver binding on the `platform` bus.
- Useful focused tests include:
  `platform_device_register_full()` with properties or software nodes, auto-id devices, ACPI vs OF matching, and error-path unwinding when resource insertion fails.
- PM behavior is observable through the bus PM ops and through `modalias` / `uevent` output in sysfs and hotplug events.
