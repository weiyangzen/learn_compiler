# Research: sources/linux/include/linux/platform_data/txx9/ndfmc.h

## Purpose
Defines TXx9 NDFMC NAND flash-controller platform data, including timing, chip-select, and partition metadata.

## Important APIs and Data Structures
- Data structures: `struct txx9ndfmc_platform_data`.
- Macros/constants: `NDFMC_PLAT_FLAG_USE_BSPRT`, `NDFMC_PLAT_FLAG_NO_RSTR`, `NDFMC_PLAT_FLAG_HOLDADD`, `NDFMC_PLAT_FLAG_DUMMYWRITE`. These are primarily flag/quirk values used by callers and consumers.
- Functions/prototypes: `txx9_ndfmc_init()`.
- `struct txx9ndfmc_platform_data` notable fields include `shift`, `gbus_clock`, `hold`, `spw`, `flags`, `ch_mask`, `wp_mask`, `wide_mask`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.

## Dependencies
The header has no direct include dependencies in the file; it relies on includers or forward declarations for any referenced types.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/txx9/ndfmc.h` is included by legacy board files, platform-device setup code, or the matching platform integration driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
