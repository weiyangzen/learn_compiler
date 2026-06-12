# Research: sources/linux/drivers/acpi/x86/utils.c

## Purpose
This file collects x86 ACPI utility quirks that do not justify separate drivers. It overrides bogus ACPI `_STA` visibility on specific hardware, forces storage D3 on Zen systems with Low Power S0, suppresses bad I2C/serdev enumeration on Android-first tablets, chooses whether ACPI AC/battery devices should be skipped, and applies one mwait-related processor quirk.

## Important APIs/Data Structures
- `override_status_ids[]` is a table of HID/path, CPU-family, optional DMI, and forced `_STA` result pairs used by `acpi_device_override_status()`.
- `bool force_storage_d3(void)` returns true for Zen CPUs on Low Power S0 firmware.
- `acpi_quirk_skip_dmi_ids[]` maps specific tablet DMI matches to bitwise quirk flags.
- Exported helpers include `acpi_quirk_skip_i2c_client_enumeration()`, `acpi_quirk_skip_serdev_enumeration()`, `acpi_quirk_skip_gpio_event_handlers()`, and `acpi_quirk_skip_acpi_ac_and_battery()`.
- `acpi_proc_quirk_mwait_check()` runs a DMI table that may set `boot_option_idle_override = IDLE_NOMWAIT`.

## Control Flow
`acpi_device_override_status()` scans `override_status_ids[]`, first filtering by CPU family and optional DMI, then matching either full ACPI path or HID/UID. On a match it overwrites the device status with either `ACPI_STA_DEFAULT` or `0`.

Android-tablet quirks work differently. A DMI match selects a quirk bitmask; helper functions then:
- skip most I2C client enumeration except known-good codec/PMIC/dock IDs,
- suppress or reroute serdev enumeration on specific UART controllers,
- skip GPIO event handlers,
- prefer or suppress ACPI AC/battery devices.

`acpi_quirk_skip_serdev_enumeration()` also contains a non-DMI special case for `DELL0501`, where it forces serdev handling and registers a `dell-uart-backlight` platform device.

## Dependencies
- ACPI HID/path matching helpers and companion lookup.
- x86 CPU feature/family detection.
- DMI system matching.
- PCI helpers for fallback UART UID inference.
- Platform device registration for the Dell UART case.

## Integration Points
- ACPI core status evaluation can call `acpi_device_override_status()`.
- I2C and serdev enumeration paths consume the skip helpers.
- Power-management code can consult `force_storage_d3()`.
- ACPI AC/battery instantiation logic can use `acpi_quirk_skip_acpi_ac_and_battery()`.

## Risks
- These quirks are hardware-policy tables; a bad DMI match can hide or fabricate devices.
- The Android-tablet skip logic intentionally deviates from firmware description and relies on other drivers to instantiate the actually present hardware.
- The Dell UART path has a side effect of registering a platform device from inside a skip helper.

## Test/Build Signals
- Several paths are gated by `CONFIG_X86_ANDROID_TABLETS`; without it, the I2C known-good table and DMI serdev skip details are stubbed out.
- Validation is system-specific: enumeration should suppress only the intended bogus devices while preserving known-good ones, and boot logs should reveal AC/battery or mwait quirk activation when relevant.
