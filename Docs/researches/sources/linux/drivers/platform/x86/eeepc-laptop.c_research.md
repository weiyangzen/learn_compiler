# Research: sources/linux/drivers/platform/x86/eeepc-laptop.c

## Purpose
This legacy Asus Eee PC ACPI driver supports hotkeys, ACPI-controlled platform attributes, touchpad LED, rfkill devices, optional PCI WLAN hotplug, hwmon fan attributes, and vendor backlight control for `ASUS010` systems.

## Important APIs/data structures
`struct eeepc_laptop` is the central per-device state, holding ACPI handles, platform/input/backlight devices, rfkill objects, hotplug state, hwmon and LED state, and DMI quirks. ACPI command arrays `cm_getv` and `cm_setv` map control methods. Sparse keymaps translate ACPI notifications to Linux input keys.

## Control flow
Module init registers a generic platform driver and the ACPI platform driver, then fails if no EeePC device probed. ACPI probe allocates state, applies DMI quirks, initializes ACPI command availability, enables camera, creates the platform sysfs device, conditionally registers vendor backlight, input, hwmon, LED, rfkill/hotplug, and ACPI notify handler. Notifications generate netlink events, route brightness events to backlight updates, and report other hotkeys through sparse keymap. Remove tears down these subsystems in reverse.

## Dependencies
It depends on ACPI method evaluation, ACPI video backlight selection, input sparse keymap, platform devices, sysfs, LED class, rfkill, PCI hotplug/rescan APIs, hwmon, EC reads for fan data, and DMI quirks.

## Integration points
It exposes a platform device named `eeepc`, input device `"Asus EeePC extra buttons"`, optional backlight named `eeepc`, hwmon device `eeepc`, rfkill devices for WLAN/Bluetooth/WWAN/WiMAX, and sysfs ACPI control attributes.

## Risks
This driver overlaps with `eeepc-wmi`; WMI systems should prefer the WMI driver unless legacy ATKD is enabled. PCI WLAN hotplug is model-sensitive and can be disabled. Many ACPI methods are optional, so initialization must tolerate `-ENODEV` selectively.

## Test/build signals
Runtime signals include successful probe of `ASUS010`, platform sysfs files, input events on hotkeys, correct ACPI backlight selection, hwmon fan readings when EC registers exist, and clean rfkill behavior across suspend/resume.
