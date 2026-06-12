# Research: sources/linux/include/linux/platform_device.h

## Purpose
Defines the Linux platform bus device model API: platform_device representation, resource lookup helpers, device registration routines, and platform_driver registration helpers.

## Important APIs and Data Structures
- Data structures: `struct platform_device`, `struct platform_device_info`, `struct platform_driver`.
- Macros/constants: `PLATFORM_DEVID_NONE`, `PLATFORM_DEVID_AUTO`, `platform_get_device_id`, `dev_is_platform`, `to_platform_device`, `to_platform_driver`, `platform_driver_register`, `platform_driver_probe`, `module_platform_driver`, `builtin_platform_driver`, `module_platform_driver_probe`, `builtin_platform_driver_probe`, `platform_create_bundle`, `platform_register_drivers`. These are primarily constant/helper macro values used by callers and consumers.
- Functions/prototypes: `platform_device_register()`, `platform_device_unregister()`, `platform_get_resource()`, `platform_get_mem_or_io()`, `platform_find_device_by_driver()`, `devm_platform_get_and_ioremap_resource()`, `devm_platform_ioremap_resource()`, `devm_platform_ioremap_resource_byname()`, `platform_get_irq()`, `platform_get_irq_optional()`, `platform_get_irq_affinity()`, `platform_irq_count()`, `devm_platform_get_irqs_affinity()`, `platform_get_resource_byname()`, `platform_get_irq_byname()`, `platform_get_irq_byname_optional()`, plus more.
- Callback hooks carried in data structures include `probe()`, `remove()`, `shutdown()`, `suspend()`, `resume()`.
- `struct platform_device` notable fields include `name`, `id`, `id_auto`, `dev`, `platform_dma_mask`, `dma_parms`, `num_resources`, `resource`; these are the fields most likely to define the driver contract.
- `struct platform_device_info` notable fields include `parent`, `fwnode`, `of_node_reused`, `name`, `id`, `res`, `num_res`, `data`; these are the fields most likely to define the driver contract.
- `struct platform_driver` notable fields include `probe() callback`, `remove() callback`, `shutdown() callback`, `suspend() callback`, `resume() callback`, `driver`, `id_table`, `prevent_deferred_probe`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.
Conditional inline stubs are part of the build-time control flow: callers can compile when a feature is disabled, while enabled builds bind to the real implementation.

## Dependencies
The header directly includes `<linux/device.h>`, so users inherit those type definitions and helper macros.
Kconfig symbols referenced in this file: `CONFIG_HAS_IOMEM`, `CONFIG_HIBERNATE_CALLBACKS`, `CONFIG_PM_SLEEP`, `CONFIG_SUPERH`, `CONFIG_SUSPEND`.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_device.h` is included by legacy board files, platform-device setup code, or the matching platform integration driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- This public kernel header is meant for cross-subsystem include use, so changes affect every compilation unit that includes it, not just one driver directory.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Callback hooks must obey the driver context that invokes them; sleeping, locking, or lifetime assumptions can be wrong if board code treats them as generic utility calls.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.
- Inline disabled-feature stubs must preserve caller expectations for return values and side effects, or disabled Kconfig builds will behave differently from enabled builds.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
