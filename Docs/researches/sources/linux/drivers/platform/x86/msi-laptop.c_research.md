# Research: sources/linux/drivers/platform/x86/msi-laptop.c

## Purpose
This legacy MSI laptop platform driver supports older MSI S270/S271/S420 and selected netbook models. It exposes brightness, wireless/rfkill, touchpad/turbo/eco/fan state, and special SCM-style hotkey handling.

## Important APIs/Data Structures
`struct quirk_entry` selects old EC, SCM-load, EC-delay, and read-only behavior. EC helpers use `ec_transaction()`, `ec_read()`, and `ec_write()` for command and standard EC addresses. The module manages platform sysfs groups, an optional backlight device, rfkill devices, an i8042 filter, delayed work, and an input sparse keymap.

## Control Flow
Init selects quirks from DMI or `force`, optionally creates a vendor backlight for old EC models, registers a platform device, optionally disables BIOS Fn-key handling for SCM models, initializes rfkill/input/i8042 handling, and creates sysfs groups. The i8042 filter watches extended scancodes and schedules delayed work to update rfkill or emit touchpad key events. Cleanup removes filters/work, rfkill, sysfs, platform device/driver, backlight, and restores auto brightness on old EC models.

## Dependencies
It depends on ACPI EC access, DMI, backlight core, ACPI video backlight selection, platform devices, rfkill, i8042 filters, input sparse-keymap, delayed work, and PM resume hooks.

## Integration Points
Userspace sees `/sys/devices/platform/msi-laptop-pf/` attributes and, for old EC models, `msi-laptop-bl` under backlight. SCM models expose rfkill devices for WLAN/Bluetooth/3G and hotkey input events.

## Risks
This driver writes raw EC state and installs an i8042 filter, so model quirks are important. Some paths default to SCM quirks when DMI does not match unless `force` changes behavior. `ec_read_only` models expose hardware state but avoid software toggles. Auto brightness is altered by default on old EC models unless the module parameter is `2`.

## Test/Build Signals
Build signals include EC, rfkill, i8042, backlight, and input support. Runtime tests should cover DMI quirk selection, old EC brightness, standard EC wireless state, SCM load bit writes, rfkill updates after hotkeys, sysfs permissions, suspend/resume SCM handling, and cleanup work cancellation.
