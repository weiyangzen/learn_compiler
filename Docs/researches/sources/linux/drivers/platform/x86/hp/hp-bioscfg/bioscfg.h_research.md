# Research: sources/linux/drivers/platform/x86/hp/hp-bioscfg/bioscfg.h

## Purpose

`bioscfg.h` defines the shared ABI, constants, data structures, macros, and function prototypes used by the HP BIOS Configuration Driver's core, WMI transport, and attribute modules.

## Important APIs/Data Structures

- WMI GUID constants identify HP BIOS base, type-specific attribute blocks, and the set-BIOS-setting method.
- `enum hp_wmi_command`, `enum hp_wmi_spm_commandtype`, and `enum hp_wmi_surestart_commandtype` define firmware command namespaces.
- `enum wmi_error_values` maps HP firmware return codes to Linux errors in `hp_wmi_error_and_message()`.
- `struct common_data` holds fields shared by all BIOS attributes: path, read-only flag, display flags, physical-presence requirement, sequence, prerequisites, and security level.
- Per-type records include `string_data`, `integer_data`, `enumeration_data`, `ordered_list_data`, `password_data`, and `secure_platform_data`.
- `struct bioscfg_priv` is the global driver state.
- Macros such as `GET_INSTANCE_ID`, `ATTRIBUTE_PROPERTY_STORE`, and `ATTRIBUTE_VALUES_PROPERTY_SHOW` generate repeated sysfs handlers.

## Control Flow

The header itself has no runtime control flow, but its macros define important behavior. `ATTRIBUTE_PROPERTY_STORE` duplicates input, enforces single-line writes, resolves the instance from the kobject name, validates the value, calls `hp_set_attribute()`, updates cached current value, sets pending reboot when physical presence is required, clears all credentials, and returns either an error or the write count.

## Dependencies

The header depends on WMI, kernel types, strings, devices, modules, and NLS. Its prototypes couple all hp-bioscfg compilation units, so signature changes must be coordinated across every module.

## Integration Points

All hp-bioscfg `.c` files include this header. It defines the firmware data limits that shape sysfs output and input validation. It also exports common attributes such as `display_name_language_code` to every attribute group.

## Risks

The sysfs store macro centralizes security-sensitive write behavior; bugs there affect every writable BIOS attribute. Shared static `kobj_attribute` objects have their mode changed by `hp_update_attribute_permissions()`, so read-only state can leak across instances if not considered. Fixed maximum array sizes mean malformed or larger firmware data is truncated.

## Test/Build Signals

Build failures will quickly expose stale prototypes or missing objects. Runtime tests should exercise each macro-generated show/store path, credential clearing after writes, read-only permission updates, and correct handling of max-size limits for prerequisites, values, encodings, and elements.
