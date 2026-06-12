# Research: sources/linux/include/linux/plist.h

## Purpose
Defines priority-list APIs for maintaining ordered lists keyed by integer priority, used by scheduler and synchronization code needing stable priority ordering.

## Important APIs and Data Structures
- Macros/constants: `PLIST_HEAD_INIT`, `PLIST_HEAD`, `PLIST_NODE_INIT`, `plist_for_each`, `plist_for_each_continue`, `plist_for_each_safe`, `plist_for_each_entry`, `plist_for_each_entry_continue`, `plist_for_each_entry_safe`, `plist_first_entry`, `plist_first_entry`, `plist_last_entry`, `plist_last_entry`, `plist_next`. These are primarily constant/helper macro values used by callers and consumers.
- Functions/prototypes: `plist_add()`, `plist_del()`, `plist_requeue()`, `plist_head_init()`, `plist_node_init()`, `plist_head_empty()`, `plist_node_empty()`, `plist_first()`, `plist_last()`.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.
Conditional inline stubs are part of the build-time control flow: callers can compile when a feature is disabled, while enabled builds bind to the real implementation.

## Dependencies
The header directly includes `<linux/container_of.h>`, `<linux/list.h>`, `<linux/plist_types.h>`, `<asm/bug.h>`, so users inherit those type definitions and helper macros.
Kconfig symbols referenced in this file: `CONFIG_DEBUG_PLIST`.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/plist.h` is included by legacy board files, platform-device setup code, or the matching priority list driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- This public kernel header is meant for cross-subsystem include use, so changes affect every compilation unit that includes it, not just one driver directory.

## Risks
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.
- Inline disabled-feature stubs must preserve caller expectations for return values and side effects, or disabled Kconfig builds will behave differently from enabled builds.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
