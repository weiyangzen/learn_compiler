# Research: sources/linux/drivers/platform/x86/asus-wmi.c

## Purpose

`asus-wmi.c` is the shared ASUS WMI implementation used by higher-level ASUS platform drivers. It wraps ASUS WMI method calls, owns the platform device lifecycle, dispatches hotkey events, and exposes model-dependent features through input, LED, rfkill, hwmon, backlight, platform profile, battery, sysfs, and debugfs interfaces.

## Important APIs and Data Structures

- `struct asus_wmi` is the central runtime object. It tracks WMI method selection, input devices, backlight devices, LED devices and workqueue, rfkill devices, fan and fan-curve state, thermal policy/profile state, battery support, GPU and RGB feature flags, hotplug state, debugfs state, and the registered `asus_wmi_driver`.
- `struct bios_args`, `struct agfn_args`, and `struct agfn_fan_args` encode arguments passed to ASUS WMI methods, including the AGFN DMA-backed interface used for older fan control.
- `asus_wmi_evaluate_method()`, `asus_wmi_get_devstate_dsts()`, and `asus_wmi_set_devstate()` are exported ASUS WMI namespace helpers for other ASUS drivers.
- `asus_hid_register_listener()`, `asus_hid_unregister_listener()`, `asus_hid_event()`, `set_ally_mcu_hack()`, and `set_ally_mcu_powersave()` are exported integration points for ASUS HID and handheld support.
- `struct asus_hid_ref` coordinates keyboard-backlight state between `asus-wmi` and HID listeners with a spinlock and a workqueue.
- `struct quirk_entry` and `struct asus_wmi_driver` come from the paired header and determine model behavior, keymaps, optional filters, tablet switch mode, and platform-specific callbacks.

## Control Flow

Registration is initiated by `asus_wmi_register_driver()`, which allows only one active ASUS WMI driver, fills a platform driver from the caller-provided `asus_wmi_driver`, and creates a bundled platform device. Probe checks for the ASUS management GUID and the caller's event GUID, runs the caller's optional probe, registers Ally s2idle handling, and calls `asus_wmi_add()`.

`asus_wmi_add()` allocates `struct asus_wmi`, runs quirk detection, initializes WMI method selection, detects feature availability, sets up platform profile, sysfs, input, fan/hwmon, custom fan curves, LEDs, rfkill, ALS quirks, USB port routing quirks, vendor backlight, ScreenPad backlight, Fn-lock, WMI event notification, optional i8042 filtering, battery extension, and debugfs. Failure paths unwind the initialized subsystems in reverse order.

WMI calls flow through `asus_wmi_evaluate_method3()` or `asus_wmi_evaluate_method5()` for integer-returning calls, `asus_wmi_evaluate_method_buf()` for buffer-returning calls, and `asus_wmi_evaluate_method_agfn()` for AGFN calls that require a DMA-capable buffer whose physical address is passed to firmware. Device-state helpers interpret ASUS presence, status, unknown, and unsupported-method bits.

WMI events enter through `asus_wmi_notify()`, are converted to event codes, optionally pass through a model key filter, then update vendor backlight, keyboard backlight, Fn-lock, tablet mode, fan/profile cycling, or sparse-keymap input events. Display toggle events may be suppressed by quirk.

LED writes are usually deferred to `led_workqueue` so ACPI/WMI calls happen outside sensitive contexts. Keyboard backlight can be owned either by native WMI support or by HID listeners; the global `asus_ref` state bridges those sources.

Fan support chooses among no fan, AGFN fan control, and Spec 8.3 WMI fan-control devices. It exposes base hwmon attributes for fan RPM, PWM mode, and temperature, plus a separate custom fan-curve hwmon device when factory curve reads succeed. Thermal policy is mapped to platform profile options and can reset custom curves when modes change.

Remove unregisters the i8042 filter and WMI notify handler, removes backlight and ScreenPad devices, input, LEDs, rfkill, debugfs, sysfs, resets fan and thermal policy to defaults, unregisters the battery hook, and frees `struct asus_wmi`.

PM callbacks refresh rfkill state, keyboard backlight, Fn-lock, tablet mode, OOBE state, and Ally-specific ACPI power control around thaw, restore, resume, and prepare.

## Dependencies

The file depends on ACPI WMI, ASUS platform data definitions, ACPI video/backlight selection, input sparse keymaps, LED class devices, rfkill, PCI and PCI hotplug, hwmon, platform profile, ACPI battery hooks, debugfs, workqueues, spinlocks, and optional i8042 filtering. It also depends on firmware-specific ASUS WMI constants and GUIDs supplied by included ASUS platform headers.

## Integration Points

- Driver consumers call `asus_wmi_register_driver()` with their keymap, event GUID, quirks, and optional callbacks.
- External ASUS modules can call exported WMI helpers and ASUS HID listener/event functions.
- Userspace integration includes input hotkeys, `/sys/class/leds`, `/sys/class/hwmon`, platform profile class devices, backlight devices, rfkill devices, ACPI battery charge threshold extension, debugfs method callers, and legacy platform sysfs attributes when enabled.
- PCI integration handles selected WLAN hotplug systems by registering a hotplug slot and reacting to ACPI bus-check notifications.
- ACPI s2idle integration registers an LPS0 restore hook for ROG Ally devices when the MCU workaround is active.

## Risks

- This is a high-blast-radius shared driver: changes can affect many ASUS laptop families and multiple userspace ABI surfaces.
- WMI firmware behavior varies by model. Many features depend on probing magic return bits, model quirks, or undocumented values, so false-positive feature detection can expose nonfunctional sysfs or hwmon controls.
- ACPI/WMI calls may not be reentrant; rfkill hotplug deliberately queues work to avoid running while firmware methods are active.
- AGFN fan control passes a physical address to firmware and requires DMA-capable memory, making allocation, buffer sizing, and struct layout especially sensitive.
- Keyboard backlight state is shared between WMI and HID paths using a global spinlock plus workqueue. Incorrect ordering can break brightness notification, listener lifetime, or registration.
- Several writes affect hardware power, GPU muxing, dGPU/eGPU state, fan curves, and thermal policy; validation must confirm firmware return codes and side effects, not only sysfs writes.
- The source snapshot contains duplicated struct fields in `asus_wmi_debug` as written, which is a build-risk signal.

## Test and Build Signals

- Build signals should cover configurations with and without deprecated attributes, ACPI video, battery hooks, hwmon, rfkill, LED, platform profile, PCI hotplug, suspend, and i8042 filter support.
- Compile checks are especially important for exported symbols, namespace annotations, firmware-attribute conditionals, duplicated field declarations, and attribute-group definitions.
- Runtime validation should include at least one standard ASUS laptop and one gaming/ROG feature set: hotkeys, keyboard backlight, rfkill, vendor backlight, platform profile, fan hwmon, custom fan curves, battery charge threshold, ScreenPad if present, suspend/resume, and WMI notification removal.
- Logs to inspect include unsupported method returns, feature probing decisions, platform-profile registration, fan mode writes, WMI notify unknown keys, rfkill hotplug mismatches, and ACPI method failures.
