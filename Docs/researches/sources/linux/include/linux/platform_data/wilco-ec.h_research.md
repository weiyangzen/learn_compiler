# Research: sources/linux/include/linux/platform_data/wilco-ec.h

## Purpose
Defines Wilco embedded-controller platform data and request/response structures for EC command transport.

## Important APIs and Data Structures
- Data structures: `struct wilco_ec_device`, `struct wilco_ec_request`, `struct wilco_ec_response`, `struct wilco_ec_message`, `struct wilco_ec_property_msg`.
- Enums: `enum wilco_ec_msg_type`.
- Macros/constants: `WILCO_EC_FLAG_NO_RESPONSE`, `EC_MAILBOX_DATA_SIZE`, `WILCO_EC_PROPERTY_MAX_SIZE`. These are primarily flag/quirk, limit/size constant values used by callers and consumers.
- Functions/prototypes: `wilco_ec_mailbox()`, `wilco_keyboard_leds_init()`, `wilco_ec_get_property()`, `wilco_ec_set_property()`, `wilco_ec_get_byte_property()`, `wilco_ec_set_byte_property()`, `wilco_ec_add_sysfs()`, `wilco_ec_remove_sysfs()`.
- `struct wilco_ec_device` notable fields include `dev`, `mailbox_lock`, `io_command`, `io_data`, `io_packet`, `data_buffer`, `data_size`, `debugfs_pdev`; these are the fields most likely to define the driver contract.
- `struct wilco_ec_request` notable fields include `struct_version`, `checksum`, `mailbox_id`, `mailbox_version`, `reserved`, `data_size`, `__packed`, `struct_version`; these are the fields most likely to define the driver contract.
- `struct wilco_ec_response` notable fields include `struct_version`, `checksum`, `result`, `data_size`, `reserved`, `data`, `__packed`; these are the fields most likely to define the driver contract.
- `struct wilco_ec_message` notable fields include `type`, `flags`, `request_size`, `request_data`, `response_size`, `response_data`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.

## Dependencies
The header directly includes `<linux/mutex.h>`, `<linux/types.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/wilco-ec.h` is included by legacy board files, platform-device setup code, or the matching platform integration driver so both sides agree on the platform data layout.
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
