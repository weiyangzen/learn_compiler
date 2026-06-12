# Research: sources/linux/drivers/platform/x86/touchscreen_dmi.c

## Purpose
Provides DMI- and command-line-based touchscreen fixups for x86 tablets whose ACPI tables omit or misdescribe touchscreen properties. It attaches software-node properties such as dimensions, axis inversion, swapped axes, firmware names, Silead pen/home-button metadata, and selected EFI embedded firmware descriptors to matching I2C touchscreen clients.

## Important APIs/Data Structures
`struct ts_dmi_data` combines an `efi_embedded_fw_desc`, an ACPI/I2C device-name prefix, and a `property_entry` array. `touchscreen_dmi_table` maps many DMI signatures to those data objects. `ts_cmdline_props` and `ts_parse_props()` support the `i2c_touchscreen_props=` kernel parameter. The file uses `device_create_managed_software_node()`, `bus_register_notifier()`, `i2c_verify_client()`, `dmi_first_match()`, and EFI embedded firmware descriptors consumed by the firmware loader path.

## Control Flow
At `arch_initcall`, `ts_dmi_init()` checks for command-line properties and a DMI table match. Command-line data takes precedence, while DMI-provided embedded firmware metadata can still be copied into it. If a property table exists, an I2C bus notifier is registered before ACPI enumerates devices. On `BUS_NOTIFY_ADD_DEVICE`, `ts_dmi_notifier_call()` verifies the device is an I2C client and `ts_dmi_add_props()` attaches the selected properties when the client has an ACPI companion and its name starts with the configured ACPI name.

## Dependencies
Depends on Linux DMI, ACPI, I2C, property/software-node, notifier, string parsing, and EFI embedded firmware support. The actual touchscreen drivers consume the attached properties; this file does not drive hardware directly.

## Integration Points
Integrates with I2C touchscreen drivers such as Silead, Goodix, Chipone, Atmel, and others by providing firmware names and device properties. It also interacts with early init ordering so fixups are present before ACPI-created I2C devices bind to their real drivers.

## Risks
DMI matches and firmware hashes are board-specific and easy to regress when adding unsorted or overly broad entries. The ACPI name prefix matching can miss devices with unexpected names or accidentally match a related device. The command-line parser mutates static command-line text and supports only 16 properties. Init ordering is important because late notifier registration would miss ACPI-enumerated clients.

## Test/Build Signals
Build coverage comes from compiling the platform x86 drivers with I2C, ACPI, DMI, software-node, and EFI embedded firmware support enabled. Runtime signals include matching DMI output, successful creation of device software nodes, touchscreen driver logs showing consumed properties/firmware, and absence of `failed to add properties` or notifier registration errors.
