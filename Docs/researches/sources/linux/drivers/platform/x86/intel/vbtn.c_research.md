# Research: sources/linux/drivers/platform/x86/intel/vbtn.c

## Purpose
This platform ACPI driver handles Intel Virtual Button devices (`INT33D6`) by translating ACPI notification codes into Linux input key and switch events. It supports power, Windows, volume, rotation-lock, and selected tablet-mode switch reporting.

## Important APIs/data structures
`struct intel_vbtn_priv` stores mutex protection, input devices, feature flags, dual-accelerometer detection, and wakeup state. Sparse keymaps map ACPI event codes to `KEY_*` and `SW_TABLET_MODE` events. `detect_tablet_mode()` evaluates ACPI `VGBS`; `notify_handler()` dispatches ACPI notifications to sparse-keymap reporting.

## Control flow
`intel_vbtn_probe()` detects ACPI methods `VBDL` and `VGBS`, filters switch support through DMI and dual-accelerometer checks, allocates input devices, installs the ACPI notify handler, invokes `VBDL` for button setup, reads initial tablet mode, and enables wakeup. Notifications are serialized by a mutex, mapped to button or switch input devices, and optionally auto-released. PM prepare marks wakeup mode; resume clears it and refreshes switch state.

## Dependencies
The driver depends on ACPI, DMI, Linux input, sparse-keymap, platform devices, PM wakeup, and `dual_accel_detect.h`. ACPI methods used in this file are `VBDL` and `VGBS`.

## Integration points
It registers as platform driver `intel-vbtn` with ACPI match `INT33D6`. It exposes input devices named `Intel Virtual Buttons` and `Intel Virtual Switches` when the firmware and allow-list permit them. It also marks the EC GPE for wake so virtual buttons can wake the system.

## Risks
Many non-convertible systems return misleading `VGBS` values, so switch reporting is allow-listed to avoid disabling built-in keyboard/touchpad in userspace. Switch devices may be registered late when events arrive. Wake-mode handling deliberately suppresses button evdev events after wake, matching ACPI button behavior.

## Test/build signals
Build requires sparse keymap and ACPI support. Runtime signals include input devices appearing only on systems with `VBDL` or allow-listed `VGBS`, warnings for button events on devices without buttons, and refreshed tablet mode after resume.
