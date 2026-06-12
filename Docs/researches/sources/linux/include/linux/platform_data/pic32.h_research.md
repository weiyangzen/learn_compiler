# Research: sources/linux/include/linux/platform_data/pic32.h

## Purpose
Defines PIC32 platform data helpers for clocks, pinctrl, reset, or other SoC integration points used by PIC32 platform drivers.

## Important APIs and Data Structures
- Macros/constants: `PIC32_CLR`, `PIC32_SET`, `PIC32_INV`, `PIC32_BASE_CONFIG`, `PIC32_BASE_OSC`, `PIC32_BASE_RESET`, `PIC32_BASE_PPS`, `PIC32_BASE_UART`, `PIC32_BASE_PORT`, `PIC32_BASE_DEVCFG2`, `pic32_syskey_unlock`, `pic32_syskey_unlock`. These are primarily constant/helper macro, register/resource constant values used by callers and consumers.
- Functions/prototypes: `pic32_syskey_unlock_debug()`.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.

## Dependencies
The header directly includes `<linux/types.h>`, so users inherit those type definitions and helper macros.
Kconfig symbols referenced in this file: `CONFIG_MACH_PIC32`.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/pic32.h` is included by legacy board files, platform-device setup code, or the matching platform integration driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
