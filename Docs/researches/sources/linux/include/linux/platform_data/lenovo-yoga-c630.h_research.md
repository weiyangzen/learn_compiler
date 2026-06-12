# Research: sources/linux/include/linux/platform_data/lenovo-yoga-c630.h

## Purpose
Declares Lenovo Yoga C630 platform hooks shared by platform-specific support code, primarily for EC or device-property integration on that machine.

## Important APIs and Data Structures
- Macros/constants: `YOGA_C630_MOD_NAME`, `YOGA_C630_DEV_UCSI`, `YOGA_C630_DEV_PSY`, `YOGA_C630_UCSI_WRITE_SIZE`, `YOGA_C630_UCSI_CCI_SIZE`, `YOGA_C630_UCSI_DATA_SIZE`, `YOGA_C630_UCSI_READ_SIZE`, `LENOVO_EC_EVENT_USB`, `LENOVO_EC_EVENT_UCSI`, `LENOVO_EC_EVENT_HPD`, `LENOVO_EC_EVENT_BAT_STATUS`, `LENOVO_EC_EVENT_BAT_INFO`, `LENOVO_EC_EVENT_BAT_ADPT_STATUS`. These are primarily constant/helper macro, limit/size constant values used by callers and consumers.
- Functions/prototypes: `yoga_c630_ec_read8()`, `yoga_c630_ec_read16()`, `yoga_c630_ec_register_notify()`, `yoga_c630_ec_unregister_notify()`, `yoga_c630_ec_ucsi_get_version()`, `yoga_c630_ec_ucsi_write()`, `yoga_c630_ec_ucsi_read()`.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.

## Dependencies
The header has no direct include dependencies in the file; it relies on includers or forward declarations for any referenced types.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/lenovo-yoga-c630.h` is included by legacy board files, platform-device setup code, or the matching platform integration driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
