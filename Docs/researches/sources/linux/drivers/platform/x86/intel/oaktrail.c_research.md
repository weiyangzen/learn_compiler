# Research: sources/linux/drivers/platform/x86/intel/oaktrail.c

## Purpose
This legacy platform driver provides Oaktrail ACPI EC controls for backlight brightness and RF kill switches for WiFi, Bluetooth, GPS, and WWAN.

## Important APIs/Data Structures
Global platform/backlight/rfkill pointers track registered devices. EC register constants define device-state bit masks and backlight brightness/control addresses. `oaktrail_rfkill_ops` writes EC radio bits, and `oaktrail_bl_ops` reads/writes EC brightness.

## Control Flow
Module init requires ACPI and either DMI match or `force=1`, registers a platform driver/device, optionally registers a vendor backlight, then registers four rfkill devices. Backlight updates write brightness and a control command to EC space. RF kill set reads current EC device state and sets or clears the relevant radio bit. Exit unregisters backlight, rfkill devices, platform device, and driver.

## Dependencies
The driver depends on ACPI EC access, DMI, backlight core, rfkill, platform devices, and ACPI video backlight type selection.

## Integration Points
It exposes `/sys/class/backlight/intel_oaktrail/` when vendor backlight is selected and rfkill devices for radio control. DMI matching is for product name `OakTrail platform`.

## Risks
Global cleanup unconditionally calls backlight unregister even if the device was not registered, which depends on helper tolerance. `set_backlight_brightness()` checks an unsigned byte against `< 0`, which is ineffective. The `force` parameter can run EC writes on unvalidated systems.

## Test/Build Signals
Build is controlled by `CONFIG_INTEL_OAKTRAIL`. Runtime signals include DMI recognition or forced load, successful rfkill registration, correct EC brightness round-trips, and absence of ACPI video backlight conflicts.
