# Research: sources/linux/drivers/platform/x86/intel/hid.c

## Purpose
This driver handles Intel ACPI HID hotkey events, optional 5-button array events, and selected tablet-mode switch reports. It converts ACPI notify and method data into standard Linux input events and manages wake behavior.

## Important APIs/Data Structures
`struct intel_hid_priv` stores hotkey, button-array, and switch input devices plus wakeup state. Sparse keymaps translate Intel event IDs to Linux key codes. DMI tables gate 5-button-array support and reliable `SW_TABLET_MODE` reporting. DSM function enums map to ACPI method names such as `HDMM`, `HDSM`, `HDEM`, `HEBC`, and `VGBS`.

## Control Flow
Probe initializes DSM capability bits, verifies simple mode, decides tablet-switch policy from module parameters, DMI, and dual-accelerometer detection, registers input devices, installs an ACPI notify handler, enables hotkeys/button arrays, enables HID power button handling, and marks the EC GPE for wake. Notifications either wake the system during suspend or report hotkey, array, power, or tablet-mode events. PM callbacks disable features across suspend/freeze and restore them on resume.

## Dependencies
The file depends on ACPI notify/DSM support, input core, sparse-keymap, DMI, platform devices, suspend helpers, and `dual_accel_detect.h`.

## Integration Points
It binds ACPI IDs including `INT33D5` and multiple `INTC10xx` IDs. Userspace sees input devices named `Intel HID events`, `Intel HID 5 button array`, and optionally `Intel HID switches`.

## Risks
Firmware varies widely, so DMI allow/deny behavior is central. Incorrect tablet-mode enablement can report false convertible state. Wake-mode filtering intentionally suppresses duplicate or non-wake events; mistakes there can cause missed wakeups or spurious wakeups. DSM fallback to legacy methods must match firmware support.

## Test/Build Signals
Build is controlled by `CONFIG_INTEL_HID_EVENT`. Runtime signals include successful mode read, installed ACPI notify handler, correct key events for `0xc0` and array scancodes, correct `SW_TABLET_MODE` only on authorized systems, and suspend/resume without lost hotkey enablement.
