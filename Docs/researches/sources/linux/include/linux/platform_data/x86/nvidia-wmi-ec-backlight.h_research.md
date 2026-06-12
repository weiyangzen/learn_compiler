# Research: sources/linux/include/linux/platform_data/x86/nvidia-wmi-ec-backlight.h

## Purpose
Defines platform data for NVIDIA WMI EC backlight support on x86 systems.

## Important APIs and Data Structures
- Data structures: `struct wmi_brightness_args`.
- Enums: `enum wmi_brightness_method`, `enum wmi_brightness_mode`, `enum wmi_brightness_source`.
- Macros/constants: `WMI_BRIGHTNESS_GUID`. These are primarily constant/helper macro values used by callers and consumers.
- `struct wmi_brightness_args` notable fields include `mode`, `val`, `ret`, `ignored`; these are the fields most likely to define the driver contract.

## Control Flow
There is no executable control flow in this header. Control flow emerges when board setup populates these structures and the matching driver interprets the fields during probe, suspend/resume, interrupt handling, or remove paths.

## Dependencies
The header has no direct include dependencies in the file; it relies on includers or forward declarations for any referenced types.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/x86/nvidia-wmi-ec-backlight.h` is included by legacy board files, platform-device setup code, or the matching x86 platform driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
