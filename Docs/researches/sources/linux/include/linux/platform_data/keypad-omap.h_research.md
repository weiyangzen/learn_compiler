# Research: sources/linux/include/linux/platform_data/keypad-omap.h

## Purpose
Describes OMAP keypad platform data, providing matrix dimensions, debounce, row/column GPIO information, and power-management behavior for the keypad driver.

## Important APIs and Data Structures
- Data structures: `struct omap_kp_platform_data`.
- Macros/constants: `omap_readw`, `omap_writew`, `GROUP_SHIFT`, `GROUP_0`, `GROUP_1`, `GROUP_2`, `GROUP_3`, `GROUP_MASK`. These are primarily constant/helper macro values used by callers and consumers.
- `struct omap_kp_platform_data` notable fields include `rows`, `cols`, `keymap_data`, `rep`, `delay`, `dbounce`; these are the fields most likely to define the driver contract.

## Control Flow
There is no executable control flow in this header. Control flow emerges when board setup populates these structures and the matching driver interprets the fields during probe, suspend/resume, interrupt handling, or remove paths.

## Dependencies
The header directly includes `<linux/input/matrix_keypad.h>`, so users inherit those type definitions and helper macros.
Kconfig symbols referenced in this file: `CONFIG_ARCH_OMAP1`.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/keypad-omap.h` is included by legacy board files, platform-device setup code, or the matching keypad/input driver so both sides agree on the platform data layout.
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
