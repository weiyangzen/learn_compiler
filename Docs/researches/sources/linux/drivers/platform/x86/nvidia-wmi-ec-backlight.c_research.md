# Research: sources/linux/drivers/platform/x86/nvidia-wmi-ec-backlight.c

## Purpose
This WMI driver exposes NVIDIA EC-controlled display backlight as a Linux firmware backlight device when ACPI video detection selects the NVIDIA WMI EC path.

## Important APIs/Data Structures
`wmi_brightness_notify()` wraps WMI brightness methods using `struct wmi_brightness_args` from NVIDIA platform data. Backlight ops implement `.update_status` and `.get_brightness`. The WMI ID table matches `WMI_BRIGHTNESS_GUID`.

## Control Flow
Probe rejects binding unless `force` is set or `acpi_video_get_backlight_type()` returns `acpi_backlight_nvidia_wmi_ec`. It queries maximum brightness and current brightness, marks the backlight as `BACKLIGHT_FIRMWARE`, and registers `nvidia_wmi_ec_backlight`. Get/set operations call the WMI brightness level method in get or set mode.

## Dependencies
It depends on WMI device methods, ACPI status handling, backlight core, ACPI video backlight selection, and NVIDIA WMI EC platform-data definitions.

## Integration Points
The driver participates in Linux backlight arbitration by exposing a firmware-type backlight only when video detection selected this source. Userspace controls brightness through the backlight class.

## Risks
The same ACPI buffer is used for input and output, so firmware must follow the expected in-place argument layout. Invalid method or mode values are rejected. The `force` parameter can override backlight selection and may conflict with other backlight providers.

## Test/Build Signals
Build signals include availability of NVIDIA WMI EC platform data and backlight APIs. Runtime tests should verify probe gating, max/current brightness queries, brightness set/get WMI calls, and behavior with `force=1`.
