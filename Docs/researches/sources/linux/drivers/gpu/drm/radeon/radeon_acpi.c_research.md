# Research: sources/linux/drivers/gpu/drm/radeon/radeon_acpi.c

## Purpose

`radeon_acpi.c` implements Radeon ACPI integration for AMD-specific ATIF and ATCS firmware methods. It verifies supported ACPI functions, configures ACPI video notifications, handles AC/battery and SBIOS display-related events, updates panel brightness on firmware hotkey requests, notifies userspace about dGPU display events on PowerXpress systems, and exposes ATCS PCIe performance request helpers.

The file is only compiled for the ACPI-enabled driver path and is declared through the conditional `radeon_acpi_*` prototypes in `radeon.h`.

## Important APIs/Data Structures

- ACPI packed response/request structures: `struct atif_verify_interface`, `struct atif_system_params`, `struct atif_sbios_requests`, `struct atcs_verify_interface`, `struct atcs_pref_req_input`, and `struct atcs_pref_req_output` mirror firmware buffer layouts.
- ATIF call path: `radeon_atif_call()` evaluates the `ATIF` ACPI method with a function ID and optional buffer parameter.
- ATIF feature parsing: `radeon_atif_parse_notification()` and `radeon_atif_parse_functions()` map firmware bitmasks into `struct radeon_atif_notifications` and `struct radeon_atif_functions` stored on `rdev->atif`.
- ATIF setup helpers: `radeon_atif_verify_interface()`, `radeon_atif_get_notification_params()`, and `radeon_atif_get_sbios_requests()` verify firmware support, discover notification routing, and fetch pending SBIOS requests.
- ATCS call path: `radeon_atcs_call()`, `radeon_atcs_parse_functions()`, and `radeon_atcs_verify_interface()` do the equivalent for the `ATCS` method and `rdev->atcs`.
- Exported PCIe helpers: `radeon_acpi_is_pcie_performance_request_supported()`, `radeon_acpi_pcie_notify_device_ready()`, and `radeon_acpi_pcie_performance_request()` expose ATCS link-speed/device-ready operations.
- Lifecycle hooks: `radeon_acpi_init()` probes ACPI support and registers `rdev->acpi_nb`; `radeon_acpi_fini()` unregisters the notifier.

## Control Flow

- Initialization starts in `radeon_acpi_init()`. It obtains the PCI device ACPI handle and exits quietly unless the ASIC is AVIVO-class, a BIOS image exists, and an ACPI handle is available.
- `radeon_acpi_init()` verifies ATCS first. Failure is logged but not fatal to ATIF setup.
- It then verifies ATIF. If ATIF verification fails, the function skips ATIF feature configuration but still registers the ACPI notifier before returning the failure code.
- When brightness-change notifications are supported, initialization scans the DRM encoder list for an LCD encoder with a backlight device and stores it in `atif->encoder_for_bl`.
- If SBIOS request support exists without system-parameter support, the code enables the system-parameter path as a workaround, then calls `radeon_atif_get_notification_params()` to determine whether ACPI events use `Notify(VGA, 0x81)` or a firmware-provided command code.
- ACPI events enter `radeon_acpi_event()`. AC adapter events call `radeon_pm_acpi_event_handler(rdev)`, and all events are then passed to `radeon_atif_handler()`.
- `radeon_atif_handler()` filters for ACPI video-class events matching the configured ATIF command code. It fetches pending SBIOS requests and handles brightness changes and dGPU display events; recognized ATIF events return `NOTIFY_BAD` to stop further propagation.
- PCIe performance requests build an `atcs_pref_req_input`, call `ATCS_FUNCTION_PCIE_PERFORMANCE_REQUEST`, parse the return value, retry on `ATCS_REQUEST_IN_PROGRESS`, and return success on `ATCS_REQUEST_COMPLETE`.

## Dependencies

- Linux ACPI APIs: `acpi_evaluate_object()`, `acpi_handle`, `union acpi_object`, `struct acpi_buffer`, `struct acpi_bus_event`, `register_acpi_notifier()`, and `unregister_acpi_notifier()`.
- Linux platform APIs: PCI device IDs, runtime PM, power supply state, backlight force updates, slab allocation, and optional VGA switcheroo support.
- DRM APIs: `drm_helper_hpd_irq_event()`, DRM encoder lists, and DRM probe/helper infrastructure.
- Radeon local headers: `atom.h`, `radeon.h`, `radeon_acpi.h`, and `radeon_pm.h` provide ACPI function constants, device state, encoder types, backlight helpers, PM event handling, and ASIC predicates.
- The code depends on `rdev->pdev`, `rdev->bios`, `rdev->mode_info`, encoder private data, `rdev->flags`, `rdev->atif`, and `rdev->atcs` being initialized consistently before ACPI init runs.

## Integration Points

- Power management: AC/DC ACPI events call `radeon_pm_acpi_event_handler()`, and ATCS PCIe performance requests are used by link speed/power policy.
- Display and backlight: ATIF brightness events call `radeon_set_backlight_level()` through the ASIC display callback and then force a backlight update on the active LVDS/eDP backlight device.
- Runtime PM and hotplug: PowerXpress dGPU display events can runtime-resume the device, emit a DRM HPD event with `drm_helper_hpd_irq_event()`, and then autosuspend.
- Driver core: `rdev->acpi_nb` connects ACPI notifications to the device, and `radeon_acpi_fini()` must undo that registration during teardown.
- `radeon.h`: `struct radeon_atif`, `struct radeon_atcs`, and conditional ACPI prototypes/stubs are the public internal interface for this file.

## Risks

- Firmware buffer parsing trusts the first two bytes as a size field before copying. The code checks minimum sizes, but malformed ACPI objects or unexpected object types would be hazardous if not constrained by ACPI method behavior.
- ATIF/ATCS version fields are logged but not validated, so newer or incompatible firmware interfaces may be partially accepted.
- `radeon_atif_call()` and `radeon_atcs_call()` return `buffer.pointer` even when the method is absent (`AE_NOT_FOUND` is not treated as a hard failure). Callers assume a usable buffer when the pointer is non-NULL.
- `radeon_acpi_init()` registers the notifier even after ATIF verification failure, so event handling must tolerate partially initialized ATIF state.
- Brightness handling casts encoder private data differently for Atom BIOS and legacy LVDS paths. Incorrect encoder selection or missing backlight pointers would break hotkey updates.
- PCIe performance requests retry only a few short-delay iterations and return success after retries are exhausted, which may mask an operation that remained in progress.
- Returning `NOTIFY_BAD` intentionally suppresses further ACPI video notification handling for ATIF events; misclassification could hide events from userspace.

## Test/Build Signals

- Build signal: ACPI-enabled builds must compile this implementation, while non-ACPI builds rely on the inline stubs in `radeon.h`.
- Initialization signal: debug logs for ATCS/ATIF versions, notification configuration, and supported functions show whether firmware methods were discovered.
- Runtime signal: AC adapter changes should trigger Radeon PM ACPI handling; panel brightness hotkeys should update the driver backlight device; PowerXpress display events should produce a DRM hotplug event.
- PCIe signal: `radeon_acpi_is_pcie_performance_request_supported()`, `radeon_acpi_pcie_notify_device_ready()`, and `radeon_acpi_pcie_performance_request()` exercise ATCS paths and should return clear errors when firmware support is absent.
- Failure signal: `ATIF buffer is too small`, `ATCS buffer is too small`, failed ACPI evaluation debug messages, missing brightness updates, missing HPD events, or unexpected notifier propagation indicate ACPI integration problems.
