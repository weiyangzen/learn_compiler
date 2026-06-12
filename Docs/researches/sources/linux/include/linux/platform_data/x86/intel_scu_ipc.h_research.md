# Research: sources/linux/include/linux/platform_data/x86/intel_scu_ipc.h

## Purpose
Defines Intel SCU IPC platform interfaces and data structures for firmware-mediated register and power operations.

## Important APIs and Data Structures
- Data structures: `struct intel_scu_ipc_data`.
- Macros/constants: `intel_scu_ipc_register`, `devm_intel_scu_ipc_register`. These are primarily constant/helper macro values used by callers and consumers.
- Functions/prototypes: `__intel_scu_ipc_register()`, `intel_scu_ipc_unregister()`, `__devm_intel_scu_ipc_register()`, `intel_scu_ipc_dev_get()`, `intel_scu_ipc_dev_put()`, `devm_intel_scu_ipc_dev_get()`, `intel_scu_ipc_dev_ioread8()`, `intel_scu_ipc_dev_iowrite8()`, `intel_scu_ipc_dev_readv()`, `intel_scu_ipc_dev_writev()`, `intel_scu_ipc_dev_update()`, `intel_scu_ipc_dev_simple_command()`, `intel_scu_ipc_dev_command_with_size()`, `intel_scu_ipc_dev_command()`.
- `struct intel_scu_ipc_data` notable fields include `mem`, `irq`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.
Conditional inline stubs are part of the build-time control flow: callers can compile when a feature is disabled, while enabled builds bind to the real implementation.

## Dependencies
The header directly includes `<linux/init.h>`, `<linux/ioport.h>`, `<linux/types.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/x86/intel_scu_ipc.h` is included by legacy board files, platform-device setup code, or the matching x86 platform driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.
- Inline disabled-feature stubs must preserve caller expectations for return values and side effects, or disabled Kconfig builds will behave differently from enabled builds.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
