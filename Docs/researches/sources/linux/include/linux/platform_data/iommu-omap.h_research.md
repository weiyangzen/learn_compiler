# Research: sources/linux/include/linux/platform_data/iommu-omap.h

## Purpose
Defines OMAP IOMMU platform data and reset names used by OMAP integration code and the OMAP IOMMU driver.

## Important APIs and Data Structures
- Data structures: `struct iommu_platform_data`.
- Callback hooks carried in data structures include `assert_reset()`, `deassert_reset()`, `device_enable()`, `device_idle()`, `set_pwrdm_constraint()`.
- `struct iommu_platform_data` notable fields include `reset_name`, `assert_reset() callback`, `deassert_reset() callback`, `device_enable() callback`, `device_idle() callback`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code.

## Dependencies
The header directly includes `<linux/platform_device.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/iommu-omap.h` is included by legacy board files, platform-device setup code, or the matching IOMMU driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Callback hooks must obey the driver context that invokes them; sleeping, locking, or lifetime assumptions can be wrong if board code treats them as generic utility calls.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
