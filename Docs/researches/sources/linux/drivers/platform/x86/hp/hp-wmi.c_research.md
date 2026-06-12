# Research: sources/linux/drivers/platform/x86/hp/hp-wmi.c

## Purpose

`hp-wmi.c` is the main HP laptop WMI extras driver. It handles HP WMI hotkeys and events, dock/tablet switches, rfkill state, legacy sysfs telemetry, platform-profile thermal modes, AC power-source profile restoration, and hwmon fan control for supported HP Omen/Victus systems.

## Important APIs/Data Structures

- `hp_wmi_perform_query()` is the central HP BIOS WMI command helper using `HPWMI_BIOS_GUID` and `struct bios_args`.
- `hp_wmi_keymap[]` maps HP hotkey scancodes to input events.
- `struct bios_rfkill2_state` and `rfkill2[]` represent newer wireless state reporting.
- Thermal profile support uses `struct thermal_profile_params`, DMI board lists, `active_platform_profile`, and platform-profile ops for generic, Omen, Victus, and Victus S paths.
- Hwmon support uses `struct hp_wmi_hwmon_priv`, fan speed queries, PWM mode handling, and a delayed keep-alive work item.
- Sysfs attributes include `display`, `hddtemp`, `als`, `dock`, `tablet`, and `postcode`.

## Control Flow

Module init checks for event and BIOS WMI GUIDs, detects zero-input-size firmware behavior, sets up input notification for events, creates a platform device for BIOS features, initializes DMI-specific thermal parameters, and probes BIOS features. BIOS setup initializes rfkill or rfkill2, hwmon, and platform-profile support. WMI notifications decode event buffers, update switches, report hotkeys, cycle platform profile for Fn+P, refresh rfkill state, or lazily create the camera-shutter input device. Platform profile setters translate Linux profile choices to firmware or EC values; power-source notifiers restore or actualize profiles when AC state changes. Hwmon reads fan speeds and writes max/manual/auto modes, reapplying manual settings before firmware timeouts.

## Dependencies

The file depends on ACPI/WMI, EC access, DMI, input/sparse-keymap, rfkill, power_supply, ACPI notifier APIs, platform_profile, hwmon, mutex/workqueue APIs, and platform devices.

## Integration Points

Userspace sees input devices for hotkeys and camera shutter, rfkill devices, legacy platform sysfs files, platform-profile controls, and an `hp` hwmon device when supported. Firmware integration occurs through HP event and BIOS WMI GUIDs plus EC offsets on selected gaming boards.

## Risks

The driver contains many DMI- and firmware-version-specific paths, so regressions can be board-specific. `zero_insize_support` changes query input sizes globally after probing one command. Platform profile state intentionally differs from EC readback on some systems, which can surprise tests that expect direct hardware echo. Hwmon fan control relies on periodic keep-alive because firmware reverts manual modes. Event buffer parsing assumes only 8- or 16-byte WMI event buffers.

## Test/Build Signals

Build tests need `ACPI_WMI`, `INPUT`, `RFKILL` compatibility, `PLATFORM_PROFILE`, `HWMON`, and power supply support. Runtime checks should cover module load with event-only, BIOS-only, and both GUIDs; hotkey reporting; rfkill setup/refresh; platform-profile registration and profile switching on Omen/Victus boards; hwmon visibility and fan writes; suspend/resume state refresh; and clean module unload.
