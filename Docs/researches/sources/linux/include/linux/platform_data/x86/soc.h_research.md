# Research: sources/linux/include/linux/platform_data/x86/soc.h

## Purpose
Defines x86 SoC platform data helpers and match descriptors used by low-level platform drivers.

## Important APIs and Data Structures
- Macros/constants: `SOC_INTEL_IS_CPU`. These are primarily constant/helper macro values used by callers and consumers.
- Functions/prototypes: `soc_intel_is_byt()`, `soc_intel_is_cht()`, `soc_intel_is_apl()`, `soc_intel_is_glk()`, `soc_intel_is_cml()`.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.
Conditional inline stubs are part of the build-time control flow: callers can compile when a feature is disabled, while enabled builds bind to the real implementation.

## Dependencies
The header directly includes `<linux/types.h>`, `<linux/mod_devicetable.h>`, `<asm/cpu_device_id.h>`, so users inherit those type definitions and helper macros.
Kconfig symbols referenced in this file: `CONFIG_X86`.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/x86/soc.h` is included by legacy board files, platform-device setup code, or the matching x86 platform driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.
- Inline disabled-feature stubs must preserve caller expectations for return values and side effects, or disabled Kconfig builds will behave differently from enabled builds.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
