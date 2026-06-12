# Research: sources/linux/drivers/platform/x86/lenovo/ymc.c

## Purpose
This is the Lenovo Yoga Mode Control WMI driver. It reports laptop/tablet posture changes as `SW_TABLET_MODE` input switch events and forwards the mode code to ideapad-laptop notifiers.

## Important APIs/Data Structures
`struct lenovo_ymc_private` stores the input device. `lenovo_ymc_keymap` maps firmware mode codes to ignored or switch events. The driver uses event GUID `06129D99-6083-4164-81AD-F092F9D773A6` and query GUID `09B0EE6E-C3FD-4243-8DA1-7911FF80BB8C`.

## Control Flow
Probe checks DMI chassis type for convertible or detachable unless `force` is set, allocates an input device, installs the sparse keymap, registers the device, and reports initial state by calling the notify path. Notify evaluates the query WMI method, validates an integer result, reports the mapped switch event, logs unknown codes, and calls `ideapad_laptop_call_notifier()`.

## Dependencies
It depends on ACPI/WMI, DMI, input sparse-keymap, and the `IDEAPAD_LAPTOP` exported notifier namespace.

## Integration Points
Userspace sees `Lenovo Yoga Tablet Mode Control switch`. The ideapad-laptop driver can react through `IDEAPAD_LAPTOP_YMC_EVENT`. The `force` module parameter allows operation outside the DMI chassis whitelist.

## Risks
The code calls the query method for every event and on probe, so firmware failures prevent state updates. Unknown posture codes are warned and still forwarded to ideapad-laptop. DMI filtering may exclude valid but incorrectly described convertibles unless forced.

## Test/Build Signals
Build signals include namespace import and sparse-keymap support. Runtime tests should verify DMI gating, initial mode report, switch events for laptop/tablet/drawing/tent codes, and ideapad notifier delivery.
