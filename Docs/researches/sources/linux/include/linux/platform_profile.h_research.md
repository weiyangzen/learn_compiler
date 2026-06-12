# Research: sources/linux/include/linux/platform_profile.h

## Purpose
Defines the platform profile abstraction for firmware or platform drivers that expose performance, balanced, quiet, and low-power profile choices.

## Important APIs and Data Structures
- Data structures: `struct platform_profile_ops`.
- Enums: `enum platform_profile_option`.
- Functions/prototypes: `platform_profile_register()`, `platform_profile_remove()`, `devm_platform_profile_register()`, `platform_profile_cycle()`, `platform_profile_notify()`.
- Callback hooks carried in data structures include `probe()`, `hidden_choices()`, `profile_get()`, `profile_set()`.
- `struct platform_profile_ops` notable fields include `probe() callback`, `hidden_choices() callback`, `profile_get() callback`, `profile_set() callback`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.

## Dependencies
The header directly includes `<linux/device.h>`, `<linux/bitops.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_profile.h` is included by legacy board files, platform-device setup code, or the matching platform profile driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- This public kernel header is meant for cross-subsystem include use, so changes affect every compilation unit that includes it, not just one driver directory.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Callback hooks must obey the driver context that invokes them; sleeping, locking, or lifetime assumptions can be wrong if board code treats them as generic utility calls.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
