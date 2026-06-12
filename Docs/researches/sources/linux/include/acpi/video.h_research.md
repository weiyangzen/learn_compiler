# Research: sources/linux/include/acpi/video.h

## Purpose
Defines the Linux ACPI video/backlight interface used by display and GPU drivers for ACPI video device registration, EDID retrieval, brightness levels, and backlight policy.

## Important APIs/Data Structures
Important structures include `acpi_video_brightness_flags` and `acpi_video_device_brightness`. Constants define display types and ACPI video notification codes. `enum acpi_backlight_type` selects backlight ownership. APIs include video register/unregister, backlight register, EDID and level queries, brightness-key handling, and backlight type detection.

## Control Flow
`CONFIG_ACPI_VIDEO` selects real functions or stubs. `acpi_video_get_backlight_type()` wraps `__acpi_video_get_backlight_type(false, NULL)`, while `acpi_video_backlight_use_native()` passes `native=true` and is intended only for GPU drivers.

## Dependencies
Includes errno and type definitions, and forward-declares `struct acpi_device`.

## Integration Points
Used by ACPI video, GPU, backlight, input, and platform drivers to coordinate firmware and native display brightness handling.

## Risks
Calling `acpi_video_backlight_use_native()` outside GPU drivers changes detection state and is explicitly unsafe. Brightness-key handling can change over time and must not be cached.

## Test/Build Signals
Build with and without `CONFIG_ACPI_VIDEO` validates stubs. Runtime signals include correct backlight device selection, EDID reads, ACPI video notifications, and brightness-key routing.
