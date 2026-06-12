# Research: sources/linux/drivers/acpi/acpi_video.c

## Purpose
This file implements the Linux ACPI video driver. It turns ACPI video bus devices and their child output devices into kernel-visible backlight, input, thermal-cooling, EDID, and notification endpoints, while applying a large set of firmware quirks for broken BIOS behavior.

## Important APIs/Data Structures
- `struct acpi_video_bus` tracks one ACPI video bus, its `_DOS/_DOD/_ROM/_GPD/_SPD/_VPO` capabilities, enumerated child devices, input device, PM notifier, and list membership.
- `struct acpi_video_device` tracks one output device, its `_BCL/_BCM/_BQC/_BCQ/_DDC` capabilities, backlight state, delayed brightness work, and cooling device.
- Exported interfaces are `acpi_video_register()`, `acpi_video_unregister()`, `acpi_video_register_backlight()`, `acpi_video_get_levels()`, `acpi_video_get_edid()`, and `acpi_video_handles_brightness_key_presses()`.
- Core firmware methods are `_DOS`, `_DOD`, `_BCL`, `_BCM`, `_BQC` or `_BCQ`, and `_DDC`.

## Control Flow
Module init calls `acpi_video_register()` immediately unless Intel OpRegion is present, in which case registration is deferred for GPU drivers. Probe checks duplicate buses, discovers bus capabilities, enumerates child ACPI devices, binds `_DOD` entries to concrete devices, optionally registers backlights, and installs ACPI notify handlers. Runtime notifications split into bus-level output switching events and device-level brightness events; brightness changes are deferred through `switch_brightness_work` to read current level, compute the next supported level, and apply `_BCM`. Resume handling restores cached brightness. Removal unregisters notify handlers, input, backlight, cooling, and per-device allocations.

## Dependencies
It depends on Linux ACPI core helpers, `auxiliary_bus`, `input`, `backlight`, `thermal`, PCI helpers, DMI quirk matching, suspend notifiers, and exported types from `<acpi/video.h>`. Firmware-dependent behavior is driven by ACPI namespace evaluation and by kernel backlight policy (`acpi_backlight_video` vs autodetect/native).

## Integration Points
GPU or platform drivers can call the exported registration helpers and can use `acpi_video_get_edid()` and `acpi_video_get_levels()`. Userspace integrates through `/sys/class/backlight`, thermal cooling devices, and input key events. The driver also participates in the ACPI notifier chain and coordinates with vendor hotkey drivers through `acpi_video_handles_brightness_key_presses()`.

## Risks
The file is dominated by firmware workarounds: `_BQC` can return indices or invalid values, `_DOD` can be incomplete, duplicate ACPI video buses can exist, and some systems change brightness in hardware despite `_DOS` requests. The driver also mixes delayed work, PM restore, ACPI notifications, and userspace-visible backlight registration, so ordering bugs can show up as double key events, incorrect brightness restoration, or duplicate backlight devices.

## Test/Build Signals
Build signals are strong: this is a normal Linux driver source with module metadata, exported symbols, and integration with auxiliary-driver probe/remove. Runtime validation is mostly behavioral: successful probe logs, backlight device creation, hotkey event delivery, EDID fetches, and restore-after-suspend behavior. DMI quirks and multiple fallback paths indicate that regression testing needs real firmware coverage rather than unit tests.
