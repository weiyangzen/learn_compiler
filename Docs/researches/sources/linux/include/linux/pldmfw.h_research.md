# Research: sources/linux/include/linux/pldmfw.h

## Purpose
Defines PLDM firmware-update data structures and helper APIs used by device drivers to parse PLDM images and drive component update flows.

## Important APIs and Data Structures
- Data structures: `struct pldmfw_record`, `struct pldmfw_desc_tlv`, `struct pldmfw_component`, `struct pldmfw`, `struct pldmfw_ops`.
- Enums: `enum pldmfw_update_mode`.
- Macros/constants: `PLDM_DEVICE_UPDATE_CONTINUE_AFTER_FAIL`, `PLDM_STRING_TYPE_UNKNOWN`, `PLDM_STRING_TYPE_ASCII`, `PLDM_STRING_TYPE_UTF8`, `PLDM_STRING_TYPE_UTF16`, `PLDM_STRING_TYPE_UTF16LE`, `PLDM_STRING_TYPE_UTF16BE`, `PLDM_DESC_ID_PCI_VENDOR_ID`, `PLDM_DESC_ID_IANA_ENTERPRISE_ID`, `PLDM_DESC_ID_UUID`, `PLDM_DESC_ID_PNP_VENDOR_ID`, `PLDM_DESC_ID_ACPI_VENDOR_ID`, `PLDM_DESC_ID_PCI_DEVICE_ID`, `PLDM_DESC_ID_PCI_SUBVENDOR_ID`. These are primarily constant/helper macro, mode/type selector values used by callers and consumers.
- Functions/prototypes: `pldmfw_op_pci_match_record()`, `pldmfw_flash_image()`.
- Callback hooks carried in data structures include `match_record()`, `send_package_data()`, `send_component_table()`, `flash_component()`, `finalize_update()`.
- `struct pldmfw_record` notable fields include `entry`, `descs`, `version_string`, `version_type`, `version_len`, `package_data_len`, `device_update_flags`, `package_data`; these are the fields most likely to define the driver contract.
- `struct pldmfw_desc_tlv` notable fields include `entry`, `data`, `type`, `size`; these are the fields most likely to define the driver contract.
- `struct pldmfw_component` notable fields include `entry`, `classification`, `identifier`, `options`, `activation_method`, `comparison_stamp`, `component_size`, `component_data`; these are the fields most likely to define the driver contract.
- `struct pldmfw` notable fields include `ops`, `dev`, `component_identifier`, `mode`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.

## Dependencies
The header directly includes `<linux/list.h>`, `<linux/firmware.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/pldmfw.h` is included by legacy board files, platform-device setup code, or the matching PLDM firmware driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- This public kernel header is meant for cross-subsystem include use, so changes affect every compilation unit that includes it, not just one driver directory.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Callback hooks must obey the driver context that invokes them; sleeping, locking, or lifetime assumptions can be wrong if board code treats them as generic utility calls.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
