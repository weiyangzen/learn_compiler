# Research: sources/linux/drivers/platform/surface/surface3-wmi.c

## Purpose

This file implements a Surface 3-specific WMI/platform driver that replaces the default ACPI lid handling with an input switch backed by a WMI lid-state query. It also coordinates with the Surface 3 SPI touchscreen ACPI device so lid notifications are delivered through a hotplug context.

## Important APIs/Data Structures

- `struct surface3_wmi` stores the touchscreen ACPI device, original `PNP0C0D` lid ACPI device, ACPI hotplug context, and input device.
- `surface3_dmi_table` restricts loading to Microsoft Surface 3 systems.
- `s3_wmi_query_block()` wraps `wmi_query_block()` and validates integer results under `s3_wmi_lock`.
- `s3_wmi_send_lid_state()` reports `SW_LID` through the input subsystem.
- `s3_wmi_check_platform_device()` scans platform devices to find the ACPI lid device and the SPI touchscreen child named `NTRG`.
- Driver lifecycle is built around a manually allocated platform device plus `platform_driver_probe()`.

## Control Flow

- Module init allocates and adds a `surface3-wmi` platform device, then probes the platform driver.
- Probe checks DMI identity, clears global state, scans platform devices, requires the SPI touchscreen ACPI node, trims the default ACPI lid device, registers an input `SW_LID` device, installs an ACPI hotplug context on the touchscreen, and reports the initial lid state.
- Hotplug notifications call `s3_wmi_hp_notify()`, which re-queries WMI and reports the switch state.
- Resume also re-sends the lid state so userspace observes the current posture after suspend.
- Remove clears the touchscreen hotplug context and re-scans the original ACPI lid device to restore default handling.

## Dependencies

- Uses ACPI, WMI, DMI, platform device, input, mutex, and SPI-related platform enumeration facilities.
- Depends on the Surface 3 WMI GUID `F7CC25EC-D20B-404C-8903-0ED4359C18AE`.
- Uses ACPI object IDs `PNP0C0D`, `SPI`, and `NTRG` to identify the relevant ACPI devices.

## Integration Points

- Exposes a Linux input device named `Lid Switch` with `EV_SW/SW_LID`.
- Temporarily removes the default ACPI lid device via `acpi_bus_trim()` and restores it with `acpi_bus_scan()`.
- Uses ACPI hotplug context on the touchscreen device to trigger lid-state updates.

## Risks

- The driver uses a single static `s3_wmi` instance and is tailored to one Surface 3 platform device.
- Probe assumes `pnp0c0d_adev` was found before calling `acpi_bus_trim()`; missing ACPI topology could cause fragile behavior.
- WMI query failures prevent state reporting and can leave the input switch stale.
- Device discovery depends on ACPI bus IDs and the immediate child walk under the SPI controller.

## Test/Build Signals

- Build signal: requires WMI, ACPI, input, DMI, and platform driver support.
- Runtime signal: on Surface 3 hardware, `/proc/bus/input/devices` or evdev should show `Lid Switch` reporting `SW_LID`.
- Resume and lid-change tests should trigger fresh WMI reads and input sync events.
- Removal should restore the default ACPI `PNP0C0D` lid path without leaving the touchscreen hotplug context installed.
