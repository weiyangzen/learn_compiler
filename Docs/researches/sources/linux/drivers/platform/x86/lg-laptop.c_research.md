# Research: sources/linux/drivers/platform/x86/lg-laptop.c

## Purpose
This driver supports LG Gram ACPI/WMI features and hotkeys. It exposes fan mode, USB charge, reader mode, Fn lock, battery charge threshold, keyboard/touchpad LEDs, WMI hotkeys, and an LG-specific ACPI operation region handler.

## Important APIs/Data Structures
Important helpers are `ggov()`, `lg_wmab()`, and `lg_wmbb()` for ACPI/WMI-like method calls. The driver has sparse keymap entries, LED class devices for keyboard backlight and touchpad LED, platform sysfs attributes, an ACPI battery hook, and an address-space handler for `LG_ADDRESS_SPACE_ID`.

## Control Flow
ACPI probe installs the address-space handler, registers a platform driver/device, infers model year from DMI product name, creates sysfs attributes, registers optional LEDs, sets up WMI input handlers, and registers the battery hook. WMI notifications report mapped hotkeys or update hardware-changed keyboard brightness. Sysfs stores call WMAB/WMBB methods; battery threshold uses WMBB for newer inferred models. Remove unwinds sysfs, LEDs, battery hook, WMI handlers, platform device, and platform driver.

## Dependencies
It depends on ACPI, WMI legacy notify APIs, DMI, input sparse-keymap, LED class, ACPI battery hooks, platform devices, and ACPI operation-region callbacks.

## Integration Points
The ACPI match is `LGEX0820`. WMI aliases include LG event GUIDs and method GUIDs. Battery devices receive `charge_control_end_threshold`; the platform device exposes additional LG controls; input userspace sees `LG WMI hotkeys`.

## Risks
Product-year inference is string-position based and controls which battery method is used. Some LED registrations are optional and return values are ignored. WMAB/WMBB return object type expectations differ by feature and must match firmware. The opregion handler mostly logs/acknowledges firmware writes, so it is not a full hardware control implementation.

## Test/Build Signals
Build signals include ACPI battery hook support, LED and WMI legacy APIs. Runtime tests should verify ACPI probe on `LGEX0820`, sysfs read/write behavior, battery threshold file creation, WMI hotkey events, LED brightness set/get, and opregion read/write logging with `fw_debug`.
