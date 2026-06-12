# Research: sources/linux/include/linux/platform_data/lm3630a_bl.h

## Purpose
Describes LM3630A backlight platform data, including LED string configuration, brightness limits, and PWM or bank mapping for the backlight driver.

## Important APIs and Data Structures
- Data structures: `struct lm3630a_platform_data`.
- Enums: `enum lm3630a_pwm_ctrl`, `enum lm3630a_leda_ctrl`, `enum lm3630a_ledb_ctrl`.
- Macros/constants: `LM3630A_NAME`, `LM3630A_MAX_BRIGHTNESS`. These are primarily constant/helper macro, limit/size constant values used by callers and consumers.
- `struct lm3630a_platform_data` notable fields include `leda_label`, `leda_init_brt`, `leda_max_brt`, `leda_ctrl`, `ledb_label`, `ledb_init_brt`, `ledb_max_brt`, `ledb_ctrl`; these are the fields most likely to define the driver contract.

## Control Flow
There is no executable control flow in this header. Control flow emerges when board setup populates these structures and the matching driver interprets the fields during probe, suspend/resume, interrupt handling, or remove paths.

## Dependencies
The header has no direct include dependencies in the file; it relies on includers or forward declarations for any referenced types.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/lm3630a_bl.h` is included by legacy board files, platform-device setup code, or the matching backlight driver so both sides agree on the platform data layout.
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
