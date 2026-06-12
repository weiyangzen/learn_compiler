# Research: sources/linux/include/linux/platform_data/x86/amd-fch.h

## Purpose
Defines AMD FCH platform data used by x86 platform drivers to locate chipset resources and expose board-specific quirks.

## Important APIs and Data Structures
- Macros/constants: `FCH_PM_BASE`, `FCH_PM_DECODEEN`, `FCH_PM_DECODEEN_SMBUS0SEL`, `FCH_PM_SCRATCH`, `FCH_PM_S5_RESET_STATUS`. These are primarily constant/helper macro, register/resource constant values used by callers and consumers.

## Control Flow
There is no executable control flow in this header. Control flow emerges when board setup populates these structures and the matching driver interprets the fields during probe, suspend/resume, interrupt handling, or remove paths.

## Dependencies
The header has no direct include dependencies in the file; it relies on includers or forward declarations for any referenced types.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/x86/amd-fch.h` is included by legacy board files, platform-device setup code, or the matching x86 platform driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
